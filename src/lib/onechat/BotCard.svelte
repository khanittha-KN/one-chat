<!-- กล่องบอทแบบใหม่ — ยึดข้อสรุปประชุมทีมดีไซน์ 17 ธ.ค. 2026 เป็นหลัก (ต้นแบบของ BA ใช้แค่อ้างอิงยูสเคส)
     ปรับจากหน้าปัจจุบัน (BotBlocks) เท่าที่ประชุมสรุป:
       · ผูกบัญชี / ลืมรหัสผ่าน / สอบถามยอด ใช้การ์ดแบบเดียวกัน: "สรุปโดยบอท" + วันที่ เวลา + สรุปสั้น ๆ ราว 3 บรรทัด
       · เคสผูกบัญชี: รวมเป็นการ์ดเดียว ตัดบรรทัด "ส่งต่อแอดมิน" และปุ่ม "ให้บอทตอบ" ที่ซ้ำ · เหลือปุ่ม "ผูกบัญชี" ปุ่มเดียว + หน้าต่างยืนยัน
       · เคสอื่นยังมี "ส่งต่อแอดมิน" และ "ให้บอทตอบ" · โหมด AI ช่วยร่าง ⇒ แอดมินส่งผ่าน "ใช้ข้อความนี้"
       · บัญชีผูกได้ 1 ต่อ 1 ⇒ ต้องแจ้งเมื่อบัญชีถูกผูกไว้แล้ว (ประชุมยังไม่มี UI · ร่างของเรา)
       · กล่อง error ส่งไม่สำเร็จ หายไปหลังแอดมินตอบเอง
       · การ์ดย่อ/ขยายได้ ค่าเริ่มต้นเปิดไว้ (ชั่วคราว) · ปุ่มอยู่กลางขอบบน ย่อแล้วมีวงกลมตัวเลข (เจ้าของงานสั่ง)
       · หน้ายืนยันหลังผูกบัญชีไม่ต้องออกแบบใหม่ ⇒ ใช้ของเดิม (ข้อความระบบ + แจ้งเตือน)
     ใช้แทน BotBlocks เมื่อ st.botNew · ข้อมูลเดียวกัน (c.bot) -->
<script>
    import ClipboardList from "@lucide/svelte/icons/clipboard-list";
    import ChevronDown from "@lucide/svelte/icons/chevron-down";
    import Link2 from "@lucide/svelte/icons/link-2";
    import SearchX from "@lucide/svelte/icons/search-x";
    import KeyRound from "@lucide/svelte/icons/key-round";
    import PlugZap from "@lucide/svelte/icons/plug-zap";
    import Sparkles from "@lucide/svelte/icons/sparkles";
    import CircleAlert from "@lucide/svelte/icons/circle-alert";
    import TriangleAlert from "@lucide/svelte/icons/triangle-alert";
    import { Button, buttonVariants } from "$lib/components/ui/button/index.js";
    import * as DropdownMenu from "$lib/components/ui/dropdown-menu/index.js";
    import * as ToggleGroup from "$lib/components/ui/toggle-group/index.js";
    import Bot from "@lucide/svelte/icons/bot";
    import PenLine from "@lucide/svelte/icons/pen-line";
    import Send from "@lucide/svelte/icons/send";
    import CircleOff from "@lucide/svelte/icons/circle-off";
    import RotateCcw from "@lucide/svelte/icons/rotate-ccw";
    import MessageSquareText from "@lucide/svelte/icons/message-square-text";
    import Clock from "@lucide/svelte/icons/clock";
    import * as Dialog from "$lib/components/ui/dialog/index.js";
    import * as RadioGroup from "$lib/components/ui/radio-group/index.js";
    import Status from "./ui/Status.svelte";
    import { BOT, TODAY, money, maskNo, nowT } from "./data.js";
    import { chApi, aiChannel, sendText, openSettings } from "./store.svelte.js";
    import CircleCheck from "@lucide/svelte/icons/circle-check";
    import X from "@lucide/svelte/icons/x";
    import { db, st, bindMember, findMembers, push, lookup, setAiMode, aiModeOf, setView, pwOpen } from "./store.svelte.js";
    // v3 = แบบที่ 3 (ไวร์เฟรม SmartBOT): part "bar" = แถบสถานะใต้หัวห้องแชท · part "draft" = แถบคำตอบที่ AI แนะนำเหนือช่องพิมพ์
    let { c, head, v2 = false, v3 = false, part = "bar" } = $props();

    const b = $derived(c.bot || {});
    const k = $derived(b.kind);
    // เปิด/ย่อ: ปุ่มกลางขอบบนของกล่อง Smart Bot (เจ้าของงานสั่ง 17 ธ.ค. 2026) · ย่อแล้วแสดงจำนวนเรื่องที่รอในวงกลม
    const open = $derived(st.botOpen);
    let ask = $state(null); // สมาชิกที่รอยืนยันผูก
    let picking = $state(false); // หน้าต่างเลือกบัญชี (พบหลายบัญชี)
    let sel = $state(""); // username ที่แอดมินเลือก

    const draftMode = $derived(aiModeOf(c) === "draft");
    // สมาชิกที่บอทค้นเจอ 1 ราย
    const found = $derived(k === "bind" ? b.bind?.member || (b.bind?.match ? db.cases.find((x) => x.id === b.bind.match) : null) : null);
    // พบหลายบัญชี + มีรายการให้เลือก (ฟ้า · เจ · มายด์): กดผูกบัญชี ⇒ หน้าต่างเลือกบัญชี (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const pick = $derived(k === "bind" && !found && b.bind?.pick?.length ? b.bind.pick : null);
    // พบหลายสมาชิก (เคสปอนด์): กดผูกบัญชี ⇒ ต้องถามลูกค้าก่อนว่าเป็นบัญชีไหน แล้วค่อยผูก (เจ้าของงานสั่ง 17 ธ.ค. 2026)
    const many = $derived(pick || (k === "bind" && !b.bind?.match && b.bind?.q ? findMembers(b.bind.q) : []));
    // ไม่พบบัญชี (เคส Kan P.): ไม่มีปุ่มผูกบัญชี เพราะกดแล้วไม่มีอะไรให้ผูก ⇒ AI ร่างขอข้อมูลใหม่ตั้งแต่แรก · ส่งแล้วรอลูกค้า (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const nf = $derived(k === "bind" && !!b.bind?.q && !b.bind?.done && !found && !many.length);
    // ข้อมูลตรงหลายบัญชี (เจ · ฟ้า · มายด์ · เจ้าของงานสั่ง 18 ธ.ค. 2026 ให้ฟ้ากับมายด์เหมือนเจ): ระบุบัญชีไม่ได้
    //   ข้อความต่อเคสอยู่ใน bind.multi { title หัวกล่อง · hit คำต่อท้าย "พบ N บัญชี…" · note แถบเหลือง · wait ป้ายรอลูกค้า }
    // เดิม (เคสเจ): ระบุบัญชีจากเบอร์ไม่ได้ ⇒ AI ร่างขอ username + แถบเหลืองบอกแอดมินว่าเพราะอะไร · ไม่มีปุ่มผูกบัญชี (ประชุม 18 ธ.ค. 2026 ช่วงเย็น)
    const mp = $derived(k === "bind" && !!b.bind?.multi && !b.bind?.done && !found);
    const reask = $derived(nf || mp); // ร่างขอข้อมูลใหม่ทันที ไม่ต้องกดปุ่มก่อน
    // ไม่พบสมาชิก (เคส Kan P.): กดผูกบัญชี ⇒ แจ้งลูกค้าว่าค้นไม่เจอ ขอให้ส่งข้อมูลใหม่ (เจ้าของงานสั่ง 17 ธ.ค. 2026)
    const ASK_TEXT = $derived(
        b.bind?.askText ||
        (many.length
            ? "พบหลายบัญชีที่ใกล้เคียงกันค่ะ รบกวนแจ้ง username เต็ม หรือเบอร์โทรที่ใช้สมัครค่ะ"
            : "ไม่พบบัญชีจาก" + (b.bind?.sent || "ข้อมูลนี้") + " ค่ะ รบกวนตรวจสอบแล้วส่ง username หรือเบอร์โทรที่ใช้สมัครอีกครั้งค่ะ"),
    );
    // ผูกได้ 1 ต่อ 1: ยูสนี้ผูกกับแชทอื่นอยู่แล้ว?
    const taken = $derived(found ? db.cases.find((x) => x.id !== c.id && !x.unbound && x.user.username === found.user.username) : null);
    // ส่งอัตโนมัติไม่สำเร็จ ⇒ หายเมื่อแอดมินตอบเอง
    const answered = $derived.by(() => {
        const m = c.msgs[c.msgs.length - 1];
        return !!m && m.who === "admin" && m.by !== BOT;
    });
    const failOn = $derived(!!b.fail && !answered && !b.fail.ack);
    // ตั้งค่า › Smart Bot › อนุญาตส่งผ่าน Messaging API ของ Channel นี้แล้ว ⇒ กล่องแดงเปลี่ยนเป็นแจ้งว่าแก้แล้ว · แอดมินกดปิดเอง (เจ้าของงานสั่ง 17 ธ.ค. 2026)
    const apiFixed = $derived(failOn && !!chApi[c.merchant]);
    // ผูกบัญชีแล้ว ⇒ การ์ดยังอยู่พร้อมร่างตอบลูกค้าต่อ (เจ้าของงานสั่ง 18 ธ.ค. 2026) · หายเมื่อแอดมินตอบลูกค้า
    const done = $derived(k === "bind" && !!b.bind?.done);
    // ข้อความที่แอดมินส่งหลังผูกบัญชี: 0 = ร่างแจ้งผลผูกบัญชี · 1 = ร่างข้อความปิดท้าย (ยินดีให้บริการ) · 2 = จบ ซ่อนกล่อง (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const replies = $derived(done ? c.msgs.slice(b.bind.at ?? 0).filter((m) => m.who === "admin" && m.by !== BOT).length : 0);
    // ลืมรหัสผ่าน: แอดมินเปลี่ยนรหัสผ่านจากแผงขวาแล้ว (ข้อความระบบ "เปลี่ยนรหัสผ่านของ …") ⇒ ร่างเปลี่ยนเป็นแจ้งลูกค้า · ส่งแล้วกล่องปิด (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const pwAt = $derived(k === "password" ? c.msgs.findLastIndex((m) => m.who === "sys" && (m.text || "").startsWith("เปลี่ยนรหัสผ่านของ ")) : -1);
    const pwDone = $derived(pwAt >= 0);
    const pwSent = $derived(pwDone && c.msgs.slice(pwAt + 1).some((m) => m.who === "admin" && m.by !== BOT));
    // จบเคส (แอดมินส่งข้อความแล้ว) ⇒ กล่องหาย หัวกล่องกลับเป็นปกติ (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const show = $derived(!!k && !b.closed && !pwSent && (failOn || (k === "bind" ? !!b.bind : !!b.summary)));

    // ประโยคสรุปบรรทัดเดียวใต้หัวการ์ด ตัวใหญ่อ่านง่าย ไม่มีป้ายนำ · ตัดบรรทัด "เรื่อง" (เจ้าของงานสั่ง 17 ธ.ค. 2026 · ให้กินพื้นที่น้อยลง)
    //   ผูกบัญชี = สิ่งที่ลูกค้าส่ง + ผลที่บอทค้น · เคสอื่น = เหตุผลที่ส่งต่อแอดมิน
    const lead = $derived.by(() => {
        // ภาษาทางการ (เจ้าของงานสั่ง 17 ธ.ค. 2026) · ข้อมูลชุดเดียวกับแบบปัจจุบัน จึงแปลงคำตอนแสดงผล
        if (done) return "ผูกบัญชี " + b.bind.done + " กับแชทนี้แล้ว" + (replies ? " · แจ้งลูกค้าแล้ว" : "");
        if (pwDone) return "เปลี่ยนรหัสผ่านของ " + c.user.username + " แล้ว · แจ้งรหัสผ่านใหม่ให้ลูกค้า";
        // บัญชีที่ลูกค้าส่งมาผูกกับแชทอื่นแล้ว (เคสต้น): ลูกค้าขอเช็คยอด ไม่ได้ขอผูก (เจ้าของงานสั่ง 18 ธ.ค. 2026)
        if (taken) return "ลูกค้าขอ" + (b.bind?.want || "เช็คยอด") + "ของบัญชี " + found.user.username + " (เบอร์ " + found.user.mobile + ")";
        if (mp) return (b.bind.text || "").replace(" มา · บอทค้นแล้วพบหลายสมาชิก", " · พบ " + many.length + " บัญชี" + (b.bind.multi.hit || "ที่ตรงกัน")).replace("ลูกค้าส่งยูสเซอร์ ", "ลูกค้าส่งชื่อผู้ใช้ ");
        if (k === "bind")
            // เบอร์แสดงเต็มในกล่องแบบใหม่ (เจ้าของงานสั่ง 18 ธ.ค. 2026) · ข้อมูลชุดเดิมปิดเลขไว้ (แบบปัจจุบันตาม staging) จึงแทนกลับตอนแสดงผล
            return (b.bind?.text || "")
                // ลูกค้าส่งเบอร์เดียวกับบัญชีที่พบ ⇒ ไม่แสดงเบอร์ซ้ำท้ายประโยค
                .replace(found && b.bind?.text?.includes("เบอร์ " + found.user.mobile + " มา") ? " (เบอร์ " + maskNo(found.user.mobile) + ")" : "\u0000", "")
                .replace(found ? maskNo(found.user.mobile) : "\u0000", found ? found.user.mobile : "")
                .replace(" มา · บอทค้นแล้วพบหลายสมาชิก", pick ? " · พบ " + pick.length + " บัญชีที่ตรงกัน โปรดเลือกบัญชีของลูกค้าก่อนผูก" : " มา · บอทค้นแล้วพบหลายสมาชิก")
                .replace(" มา · บอทค้นแล้วตรง 1 ยูส: ", " · พบบัญชีที่ตรงกัน 1 บัญชี: ")
                .replace(" มา · บอทค้นแล้วพบหลายสมาชิก", " · พบบัญชีที่ใกล้เคียงหลายบัญชี")
                .replace(" มา · บอทค้นแล้วไม่พบสมาชิก", " · ไม่พบบัญชีที่ตรงกัน")
                .replace("ลูกค้าส่งยูสเซอร์ ", "ลูกค้าส่งชื่อผู้ใช้ ");
        if (k === "withdraw") return ""; // หัวกล่องบอกแล้วว่าถอนเงินไม่ได้ (ประชุม 18 ธ.ค. 2026)
        const s = b.summary?.rows || [];
        return (s.find((r) => r[0] === "ส่งต่อแอดมิน") || [])[1] || "";
    });
    // คำตอบที่ AI แนะนำ (โหมด AI ช่วยร่าง) · ยอดเงินใช้ตัวเลขเดียวกับแถบขวา
    // บัญชีถูกผูกกับแชทอื่น ⇒ ขอข้อมูลยืนยันตัวตนก่อน (ไม่บอกลูกค้าว่าผูกกับใคร) · ผูกแล้ว ⇒ แจ้งผลพร้อมยอดที่ลูกค้าขอเช็ค (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    const TAKEN_TEXT = $derived(
        "ขออภัยค่ะ บัญชี " + (found?.user.username || "นี้") + " ผูกกับ LINE อื่นไว้แล้ว จึงให้ข้อมูลในแชทนี้ไม่ได้ค่ะ หากต้องการย้ายมาใช้ LINE นี้ แจ้งได้เลยค่ะ",
    );
    // ผูกบัญชีแล้ว ⇒ ตอบเรื่องที่ลูกค้าถามไว้ก่อนผูก (แต่ละเคสต่างกัน) · ส่งแล้วจบเคส ไม่มีร่างต่อ (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    //   คำตอบต่อเคสอยู่ใน bind.answer ({credit} ยอดคงเหลือ · {bank} ธนาคาร · {acct} เลขบัญชี 4 ตัวท้าย)
    const doneText = () =>
        // ไม่บอกลูกค้าว่า "ผูกบัญชีเรียบร้อยแล้ว" ตอบเฉพาะเรื่องที่ถาม (ประชุม 18 ธ.ค. 2026 ช่วงเย็น)
        (b.bind?.answer || "ยอดคงเหลือตอนนี้ {credit} บาทค่ะ")
            .replace("{credit}", money(c.credit || 0))
            .replace("{bank}", c.user.bank || "")
            .replace("{acct}", String(c.user.number || "").replace(/\D/g, "").slice(-4));
    const DONE_TEXT = $derived(doneText());
    // ถอนเงิน: ขอหลักฐานหน้าจอก่อน แล้วแจ้งว่าแอดมินรับเรื่องแล้ว (ประชุม 18 ธ.ค. 2026 ช่วงเย็น)
    const WD_TEXT = "รบกวนคุณลูกค้าส่งภาพหน้าจอตอนกดถอนเงินมาด้วยค่ะ แอดมินรับเรื่องแล้ว กำลังตรวจสอบให้ค่ะ";
    // ระบบไม่ส่งรหัสผ่านให้ลูกค้าเอง ⇒ ร่างเว้นบรรทัดท้ายให้แอดมินพิมพ์รหัสผ่านใหม่ก่อนส่ง (AI ไม่ใส่รหัสผ่านในร่าง)
    const PW_DONE_TEXT = "เปลี่ยนรหัสผ่านให้แล้วค่ะ เข้าสู่ระบบแล้วกรุณาเปลี่ยนเป็นรหัสของคุณลูกค้าเองค่ะ\nรหัสผ่านใหม่: ";
    const draft = $derived((done && DONE_TEXT) || (pwDone && PW_DONE_TEXT) || (taken && TAKEN_TEXT) || ((b.bind?.asked || reask) && !b.bind?.waiting && ASK_TEXT) || b.fail?.draft || (k === "withdraw" && WD_TEXT) || (k === "balance" ? "ยอดคงเหลือตอนนี้ " + money(c.credit || 0) + " บาทค่ะ" : b.draft) || "");
    const t = $derived(b.summary?.t || b.bind?.t || b.fail?.t || "");
    const draftOn = $derived(show && !!draft && (draftMode || !!b.bind?.asked || reask));
    // จำนวนเรื่องที่รอแอดมิน (สรุปโดยบอท · ส่งไม่สำเร็จ · คำตอบที่ AI แนะนำ)
    const count = $derived(show ? [!!lead || (k === "bind" && !!b.bind), failOn, draftOn].filter(Boolean).length : 0);

    // ---- แบบที่ 2: หัวกล่องบอกเรื่องของลูกค้า + ไอคอนตามสถานะ · โหมด AI เป็นปุ่มเลือก ----
    const MODE = { auto: ["AI ตอบอัตโนมัติ", "AI ตอบลูกค้าโดยอัตโนมัติ"], draft: ["AI ร่างคำตอบ", "แอดมินเป็นผู้ตอบลูกค้า"], off: ["ปิด AI", ""] };
    const MODE_OPTS = $derived([
        { v: "channel", icon: RotateCcw, label: "ใช้ค่าของช่องทาง", desc: "ตอนนี้: " + MODE[aiChannel(c)][0] },
        { v: "auto", icon: Bot, label: MODE.auto[0], desc: MODE.auto[1] },
        { v: "draft", icon: PenLine, label: MODE.draft[0], desc: MODE.draft[1] },
        { v: "off", icon: CircleOff, label: MODE.off[0], desc: "Smart Bot ไม่ตอบลูกค้าในแชทนี้" },
    ]);
    const TONE = {
        brand: "bg-brand/15 text-brand",
        info: "bg-info/15 text-info",
        warning: "bg-warning/15 text-warning",
        destructive: "bg-destructive/15 text-destructive",
        success: "bg-success/15 text-success",
        muted: "bg-muted text-muted-foreground",
    };
    // เรื่องที่ลูกค้าถาม (บรรทัด "เรื่อง" ของสรุปเดิม) · ไม่มี ⇒ ใช้หัวข้อที่บอทตอบ
    const topic = $derived(((b.summary?.rows || []).find((r) => r[0] === "เรื่อง") || [])[1] || (b.topic ? "ถามเรื่อง" + b.topic : ""));
    const hd = $derived.by(() => {
        if (!show) return { icon: Bot, tone: "muted", text: "Smart Bot" };
        if (apiFixed) return { icon: CircleCheck, tone: "success", text: topic || "เปิดการส่งผ่าน Messaging API แล้ว" };
        if (failOn) return { icon: CircleAlert, tone: "destructive", text: topic || "ส่งข้อความอัตโนมัติไม่สำเร็จ" };
        if (done) return { icon: CircleCheck, tone: "success", text: "ผูกบัญชีเรียบร้อยแล้ว" };
        if (pwDone) return { icon: CircleCheck, tone: "success", text: "เปลี่ยนรหัสผ่านเรียบร้อยแล้ว" };
        if (taken) return { icon: TriangleAlert, tone: "warning", text: "ขอข้อมูลบัญชีที่ผูกกับแชทอื่น" };
        if (nf) return { icon: SearchX, tone: b.bind?.waiting ? "muted" : "info", text: "ไม่พบบัญชีที่ลูกค้าส่งมา" };
        if (mp) return { icon: TriangleAlert, tone: b.bind?.waiting ? "muted" : "warning", text: b.bind.multi.title };
        if (k === "bind") return { icon: Link2, tone: taken ? "warning" : b.bind?.asked ? "muted" : "info", text: "ลูกค้าขอผูกบัญชี" };
        // สีไอคอน (เจ้าของงานสั่ง 18 ธ.ค. 2026 · เขียวซ้ำกับสำเร็จ): ฟ้า = มีงานให้แอดมิน · เทา = รอลูกค้า/ไม่มีเรื่อง · เหลือง = ระวัง · แดง = ผิดพลาด · เขียว ✓ = สำเร็จ
        return { icon: MessageSquareText, tone: "info", text: topic || "ข้อความจากลูกค้า" };
    });
    const HdIcon = $derived(hd.icon);

    // ---- แบบที่ 3: แถบสถานะใต้หัวห้องแชท (ไวร์เฟรม SmartBOT) · ใช้ข้อความชุดเดิมของกล่องบอท ----
    const BAR = { brand: "bg-brand/10", info: "bg-info/10", warning: "bg-warning/10", destructive: "bg-destructive/10", success: "bg-success/10", muted: "bg-surface-chrome" };
    const TXT = { brand: "text-brand", info: "text-info", warning: "text-warning", destructive: "text-destructive", success: "text-success", muted: "text-muted-foreground" };
    const bar = $derived.by(() => {
        const m = MODE[aiModeOf(c)];
        if (!show) return { tone: "muted", icon: Bot, title: "Smart Bot · " + m[0], sub: m[1] || "Smart Bot ไม่ตอบลูกค้าในแชทนี้" };
        if (apiFixed) return { tone: "success", icon: CircleCheck, title: "เปิดการส่งผ่าน Messaging API แล้ว", sub: "หากผู้ช่วย (OA) ไม่ได้เข้าสู่ระบบ บอทจะส่งข้อความผ่าน Messaging API แทน (ใช้โควตาข้อความ push) · สำหรับข้อความนี้ โปรดตอบลูกค้าด้วยตนเอง" };
        if (failOn) return { tone: "destructive", icon: CircleAlert, title: b.fail.title, sub: b.fail.note + " · " + API_HINT };
        if (done) return { tone: "success", icon: CircleCheck, title: "ผูกบัญชีเรียบร้อยแล้ว", sub: lead };
        if (pwDone) return { tone: "success", icon: CircleCheck, title: "เปลี่ยนรหัสผ่านเรียบร้อยแล้ว", sub: lead };
        if (k === "bind") {
            if (taken) return { tone: "warning", icon: TriangleAlert, title: "ขอข้อมูลบัญชีที่ผูกกับแชทอื่น", sub: lead + " · " + TAKEN_NOTE };
            if (nf && !b.bind?.waiting) return { tone: "info", icon: SearchX, title: "ไม่พบบัญชีที่ลูกค้าส่งมา", sub: lead };
            if (mp && !b.bind?.waiting) return { tone: "warning", icon: TriangleAlert, title: b.bind.multi.title, sub: lead + " · " + MP_NOTE };
            if (mp) return { tone: "muted", icon: Clock, title: b.bind.multi.wait, sub: lead };
            if (b.bind?.asked || nf)
                return many.length
                    ? { tone: "muted", icon: Clock, title: "รอลูกค้ายืนยันบัญชี", sub: "พบ " + many.length + " บัญชีที่ตรงกับ" + (b.bind.sent || ' "' + b.bind.q + '"') + " · โปรดยืนยันบัญชีที่ถูกต้องกับลูกค้าก่อนผูกบัญชี" }
                    : { tone: "muted", icon: Clock, title: "รอลูกค้าส่งข้อมูลอีกครั้ง", sub: 'ไม่พบบัญชีที่ตรงกับ "' + b.bind.q + '" · โปรดแจ้งให้ลูกค้าส่งข้อมูลอีกครั้งก่อนผูกบัญชี' };
            return { tone: "info", icon: Link2, title: "ลูกค้าขอผูกบัญชี", sub: lead };
        }
        if (!lead && draftOn) return { tone: "info", icon: Sparkles, title: "AI ร่างคำตอบไว้ให้แล้ว", sub: topic ? "ลูกค้าถาม: " + topic : "" };
        return { tone: "info", icon: MessageSquareText, title: "ส่งต่อแอดมิน", sub: [topic, lead].filter(Boolean).join(" · ") };
    });
    const BarIcon = $derived(bar.icon);
    const TAKEN_NOTE = $derived(taken ? "บัญชีนี้ผูกกับแชท LINE \"" + taken.name + "\" แล้ว · 1 บัญชีผูกได้กับ 1 แชทเท่านั้น โปรดยืนยันตัวตนกับลูกค้าก่อนให้ข้อมูลบัญชี หากต้องการย้ายมาแชทนี้ โปรดยกเลิกการผูกเดิมก่อน" : "");
    const API_HINT = "เปิดส่งผ่าน Messaging API ในหน้าตั้งค่าแล้ว Smart Bot จะตอบลูกค้าให้ทันที";
    const MP_NOTE = $derived(b.bind?.multi?.note || "");

    // ปุ่ม "เปิดส่งผ่าน Messaging API" พาไปหน้าตั้งค่า › Smart Bot ของ Channel นี้ (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    //   ติ๊กเปิดที่หน้าตั้งค่าแล้ว บอทส่งคำตอบที่ค้างให้ลูกค้าเอง (sendPendingViaApi ใน store)
    function enableApi() {
        openSettings("bot");
    }
    // กันพลาด: เปิด API ไว้แล้วแต่ยังมีเคสค้าง ⇒ บอทส่งคำตอบให้ลูกค้าเอง แล้วซ่อนแถบแจ้งเตือนกับร่าง
    $effect(() => {
        if (part === "draft" || !apiFixed) return;
        push(c, "admin", b.fail.draft, { by: BOT });
        closeCase();
    });
    function useDraft() {
        st.draft = draft;
        setTimeout(() => document.getElementById("msgIn")?.focus(), 0);
    }
    // "ส่งเลย": ส่งร่างให้ลูกค้าในคลิกเดียว (ประชุม 18 ธ.ค. 2026 ช่วงเย็น) · "ใช้ข้อความนี้" ใส่ร่างในช่องพิมพ์ให้แก้ก่อนส่ง (เจ้าของงานสั่งใช้ชื่อเดิม)
    //   ร่างแจ้งรหัสผ่านใหม่ไม่มีปุ่มส่งเลย เพราะแอดมินต้องพิมพ์รหัสผ่านเองก่อนส่ง
    const canSend = $derived(!pwDone);
    function sendNow() {
        if (sendText(c, draft) && st.draft.trim() === draft.trim()) st.draft = "";
    }
    // ลืมรหัสผ่าน ⇒ ไปที่ แผงขวา › สมาชิก › รหัสผ่านลูกค้า แล้วเปิดฟอร์มเปลี่ยนรหัสให้เลย (เจ้าของงานสั่ง 18 ธ.ค. 2026)
    function goPw() {
        st.panelOff = false;
        setView("panel");
        st.panelTab = "member";
        pwOpen();
        setTimeout(() => {
            const el = document.getElementById("pwNew");
            el?.scrollIntoView({ block: "center", behavior: "smooth" });
            el?.focus({ preventScroll: true });
        }, 120);
    }
    function bind() {
        if (found) {
            ask = found;
            return;
        }
        if (pick) {
            sel = "";
            picking = true;
            return;
        }
        // พบหลายราย หรือไม่พบ ⇒ ถามลูกค้าก่อน แล้วค่อยผูก
        if (b.bind?.q && many.length !== 1) {
            c.bot.bind.asked = true;
            return;
        }
        // ไม่พบ / พบหลายราย ⇒ ค้นในแผงขวาด้วยข้อมูลที่ลูกค้าส่ง (แบบหน้าปัจจุบัน)
        st.panelOff = false;
        setView("panel");
        setTimeout(() => {
            const el = document.getElementById("chkIn");
            if (el) {
                el.value = b.bind.q;
                el.dispatchEvent(new Event("input", { bubbles: true }));
                el.focus();
            }
            lookup(b.bind.q);
        }, 50);
    }
    // ต้นแบบเท่านั้น: แอดมินส่งคำถามแล้ว ⇒ จำลองลูกค้าตอบ username เต็ม ⇒ บอทค้นใหม่เจอ 1 ราย ⇒ การ์ดกลับเป็นผูกบัญชีปกติ
    $effect(() => {
        if (part === "draft") return;
        const bb = c.bot?.bind;
        if (!(bb?.asked || reask) || bb.waiting || !bb.reply) return;
        const m = c.msgs[c.msgs.length - 1];
        if (!m || m.who !== "admin" || m.by === BOT) return;
        custReplies(bb);
    });
    // โหมด AI ตอบอัตโนมัติ + ไม่พบบัญชี ⇒ บอทส่งข้อความขอข้อมูลใหม่เอง แล้วรอลูกค้า
    $effect(() => {
        if (part === "draft" || !reask || b.bind?.waiting || aiModeOf(c) !== "auto") return;
        push(c, "admin", ASK_TEXT, { by: BOT });
        if (b.bind.reply) custReplies(b.bind);
        else b.bind.waiting = true;
    });
    function custReplies(bb) {
        bb.waiting = true;
        setTimeout(() => {
            const hit = (x) => x.user.username === bb.reply || x.user.mobile === bb.reply;
            const fromPick = (bb.pick || []).find(hit);
            const mem = fromPick || db.cases.find(hit);
            const isNo = /^\d+$/.test(bb.reply);
            push(c, "cust", bb.replyText || bb.reply + " ครับ");
            if (mem) c.bot.bind = { text: "ลูกค้าส่ง" + (isNo ? "เบอร์ " : "ยูสเซอร์ ") + bb.reply + " มา · บอทค้นแล้วตรง 1 ยูส: " + mem.user.username + (isNo ? "" : " (เบอร์ " + mem.user.mobile + ")"), ...(fromPick ? { member: mem } : { match: mem.id }), answer: bb.answer, t: nowT() };
        }, 1500);
    }
    // หน้าต่างเลือกบัญชี: ไม่แน่ใจ ⇒ ปิดหน้าต่าง แล้วร่างข้อความถามลูกค้าก่อน (แบบปอนด์)
    function askFirst() {
        picking = false;
        c.bot.bind.asked = true;
    }
    function pickBind() {
        const m = (pick || []).find((x) => x.user.username === sel);
        if (!m || m.bound) return;
        picking = false;
        confirmBind(m);
    }
    function confirmBind(m = ask) {
        ask = null;
        bindMember(c, m);
        c.bot.bind = { done: m.user.username, t: nowT(), at: c.msgs.length, answer: c.bot.bind?.answer };
        c.bot.summary = null;
        // โหมด AI ตอบอัตโนมัติ ⇒ บอทตอบเรื่องที่ลูกค้าถามไว้ให้เลย แล้วจบเคส (เจ้าของงานสั่ง 18 ธ.ค. 2026)
        if (aiModeOf(c) === "auto") {
            push(c, "admin", doneText(), { by: BOT });
            closeCase();
        }
    }
    // จบเคสที่แอดมินดูแล ⇒ กล่องหาย และโหมดกลับเป็นค่าเริ่มต้นของ Channel (AI ตอบอัตโนมัติ) (ประชุม 18 ธ.ค. 2026)
    function closeCase() {
        c.bot.closed = true;
        setAiMode(c, null);
    }
    // แอดมินส่งข้อความ ⇒ จบเคส · ยกเว้นผูกบัญชีที่ยังรอลูกค้า (ยังไม่ผูก และบัญชีไม่ได้ผูกกับแชทอื่น)
    let seen = -1; // จำนวนข้อความตอนเปิดแชท (กล่องผูกกับ c.id ผ่าน {#key})
    $effect(() => {
        if (part === "draft") return;
        const n = c.msgs.length;
        if (seen < 0) seen = n;
        if (n <= seen) return;
        const fresh = c.msgs.slice(seen);
        seen = n;
        if (!c.bot || c.bot.closed || !show) return;
        if (!fresh.some((m) => m.who === "admin" && m.by !== BOT)) return;
        if (k === "bind" && !done && !taken) return;
        closeCase();
    });
</script>

<!-- ส่วนที่ใช้ร่วมกันทั้ง 2 แบบ: ปุ่มเปิด/ย่อ · ปุ่มทางขวาของสรุป · กล่องแจ้งเตือน + คำตอบที่ AI แนะนำ -->
{#snippet toggle()}
    <!-- ปุ่มเปิด/ย่อ: แท็บสี่เหลี่ยมวางบนเส้นขอบบนของส่วนตอบแชท (ไม่ทับเส้น) ติดกับท้ายแชท · ย่อแล้วมีวงกลมตัวเลขบอกจำนวนเรื่องที่รอ -->
    <button
        type="button"
        class="bg-card hover:bg-accent focus-visible:ring-ring/50 text-muted-foreground hover:text-foreground absolute bottom-[calc(100%+1px)] left-1/2 z-10 flex h-7 min-w-12 -translate-x-1/2 items-center justify-center gap-1.5 rounded-t-md border border-b-0 px-4 text-xs outline-none focus-visible:ring-3"
        aria-expanded={open}
        aria-controls={"botB-" + c.id}
        aria-label={open ? "ย่อสรุปโดย Smart Bot" : "ขยายสรุปโดย Smart Bot" + (count ? " (" + count + " รายการรอดำเนินการ)" : "")}
        onclick={() => (st.botOpen = !open)}
    >
        <ChevronDown class={"size-4.5 transition-transform motion-reduce:transition-none " + (open ? "" : "rotate-180")} aria-hidden="true" />
        {#if !open}
            <span class="text-foreground font-medium">สรุปโดย Smart Bot</span>
            {#if count}
                {#key count}
                    <span class="bg-destructive motion-safe:animate-in motion-safe:zoom-in-50 grid size-4.5 place-items-center rounded-full text-[11px] leading-none font-bold text-white tabular-nums" aria-hidden="true">{count}</span>
                {/key}
            {/if}
        {/if}
    </button>
{/snippet}

{#snippet action()}
    {#if !failOn}
        {#if k === "bind" && (b.bind?.asked || (reask && b.bind?.waiting))}
            <Status icon={Clock} class="shrink-0">{nf ? "รอลูกค้าส่งข้อมูลอีกครั้ง" : mp ? b.bind.multi.wait : "รอลูกค้ายืนยันบัญชี"}</Status>
        {:else if k === "bind" && !done && !taken && !reask}
            <Button size="sm" class="shrink-0" onclick={bind}><Link2 data-icon="inline-start" />ผูกบัญชี</Button>
        {:else if k === "password" && !pwDone && (v3 || !draftOn)}
            <Button variant="outline" size="sm" class="shrink-0" onclick={goPw}><KeyRound data-icon="inline-start" />เปลี่ยนรหัสผ่าน</Button>
        {/if}
        <!-- ไม่มีปุ่ม "ให้บอทตอบ" ในกล่องแบบใหม่แล้ว (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
    {/if}
{/snippet}

{#snippet modeMenu(size = "sm")}
<!-- โหมด AI ของลูกค้านี้: ย่อเป็นปุ่มเดียว เปิดเมนูเลือก (ข้อมูลและตัวเลือกเดิม) -->
<DropdownMenu.Root>
    <DropdownMenu.Trigger class={buttonVariants({ variant: "outline", size }) + " shrink-0"} aria-label={"โหมด AI ของลูกค้านี้: " + MODE[aiModeOf(c)][0] + (c.ai ? "" : " (ใช้ค่าของช่องทาง)") + " — เปลี่ยนโหมด"}>
        <Sparkles class="text-brand" aria-hidden="true" />{MODE[aiModeOf(c)][0]}<ChevronDown class="text-muted-foreground" aria-hidden="true" />
    </DropdownMenu.Trigger>
    <!-- เมนูโหมด: ทุกตัวเลือกมีไอคอน + ชื่อ + คำอธิบาย 1 บรรทัด ระยะเท่ากัน อ่านง่ายขึ้น (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
    <DropdownMenu.Content align="end" class="w-60 p-1.5">
        <DropdownMenu.Label class="text-muted-foreground px-2 pt-1 pb-1.5 text-xs font-medium">โหมด AI ของลูกค้านี้</DropdownMenu.Label>
        <DropdownMenu.RadioGroup bind:value={() => c.ai || "channel", (v) => setAiMode(c, v === "channel" ? null : v)}>
            {#each MODE_OPTS as o (o.v)}
                {#if o.v === "auto"}<DropdownMenu.Separator class="my-1" />{/if}
                <DropdownMenu.RadioItem value={o.v} class="data-[state=checked]:bg-accent/60 items-start gap-2.5 rounded-md py-2">
                    <o.icon class="text-muted-foreground mt-0.5 size-4" aria-hidden="true" />
                    <span class="flex min-w-0 flex-col gap-0.5 leading-tight"><span class="font-medium">{o.label}</span><span class="text-muted-foreground text-xs">{o.desc}</span></span>
                </DropdownMenu.RadioItem>
            {/each}
        </DropdownMenu.RadioGroup>
    </DropdownMenu.Content>
</DropdownMenu.Root>
{/snippet}

{#snippet extras()}
    {#if apiFixed}
        <!-- แก้แล้วจากหน้าตั้งค่า ⇒ บอกก่อนแล้วค่อยหาย (แอดมินกดปิดเอง ไม่หายตามเวลา) -->
        <div class="border-success/50 bg-success/10 flex items-start gap-2 rounded-md border px-2.5 py-1.5" role="status">
            <CircleCheck class="text-success mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            <p class="flex-1"><b>เปิดการส่งผ่าน Messaging API แล้ว</b> <span class="text-muted-foreground">· หากผู้ช่วย (OA) ไม่ได้เข้าสู่ระบบ บอทจะส่งข้อความผ่าน Messaging API แทน (ใช้โควตาข้อความ push) · สำหรับข้อความนี้ โปรดตอบลูกค้าด้วยตนเอง</span></p>
            <Button variant="ghost" size="icon-xs" class="-my-0.5 -me-1 shrink-0" aria-label="ปิดข้อความแจ้ง" onclick={() => (c.bot.fail.ack = true)}><X /></Button>
        </div>
    {:else if failOn}
        <!-- ส่งอัตโนมัติไม่สำเร็จ (ข้อความจากระบบจริง) · หายไปเมื่อแอดมินตอบเอง · ลิงก์ไป ตั้งค่า › Smart Bot -->
        <div class="border-destructive/50 bg-destructive/10 flex items-start gap-2 rounded-md border px-2.5 py-1.5" role="alert">
            <CircleAlert class="text-destructive mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            <p class="min-w-0 flex-1">
                <b>{b.fail.title}</b><br />
                <span class="text-muted-foreground">{b.fail.note} · {API_HINT}</span>
            </p>
            <!-- ปุ่มไปหน้า ตั้งค่า › Smart Bot ทางขวา แทนลิงก์ "กดที่นี่" · ชื่อปุ่มบอกสิ่งที่จะได้ (ตรงกับข้อความ "เปิดการส่งผ่าน Messaging API แล้ว") (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
            <Button variant="outline" size="xs" class="bg-card shrink-0 self-center" onclick={enableApi}><PlugZap data-icon="inline-start" />เปิดส่งผ่าน Messaging API</Button>
        </div>
    {/if}

    {#if mp && !b.bind?.waiting}
        <p class="border-warning/50 bg-warning/10 flex items-start gap-2 rounded-md border px-2.5 py-1.5" role="note">
            <TriangleAlert class="text-warning mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            <span>{MP_NOTE}</span>
        </p>
    {/if}

    {#if taken}
        <!-- บัญชีถูกผูกไว้แล้ว (ประชุม: ต้องมีการแจ้งเตือน · ยังไม่มี UI ⇒ ร่างของเรา) -->
        <p class="border-warning/50 bg-warning/10 flex items-start gap-2 rounded-md border px-2.5 py-1.5" role="note">
            <TriangleAlert class="text-warning mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            <span>{TAKEN_NOTE}</span>
        </p>
    {/if}

    {#if b.bind?.asked}
        <!-- พบหลายสมาชิก / ไม่พบ ⇒ ถามลูกค้าก่อน (ไม่ส่งรายชื่อสมาชิกคนอื่นให้ลูกค้า) -->
        <p class="bg-muted/60 flex items-start gap-2 rounded-md border px-2.5 py-1.5" role="note">
            <Clock class="text-muted-foreground mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            {#if many.length}
                <span>พบ {many.length} บัญชีที่ตรงกับ{b.bind.sent || ' "' + b.bind.q + '"'} · โปรดยืนยันบัญชีที่ถูกต้องกับลูกค้าก่อนผูกบัญชี</span>
            {:else}
                <span>ไม่พบบัญชีที่ตรงกับ "{b.bind.q}" · โปรดแจ้งให้ลูกค้าส่งข้อมูลอีกครั้งก่อนผูกบัญชี</span>
            {/if}
        </p>
    {/if}

    {#if draftOn}
        <!-- AI ช่วยร่าง ⇒ กรอบเส้นประสีเขียว (เจ้าของงานโอเค) · ปุ่ม "ใช้ข้อความนี้" + "ส่งเลย" ทางขวา -->
        <!-- แบบ 2: กรอบเต็มความกว้างกล่อง (เจ้าของงานสั่ง 18 ธ.ค. 2026 ยกเลิกกรอบกว้างตามข้อความ) · ความสูงตามข้อความ (hug) สูงสุด 128px ≈ 6 บรรทัด เกินนั้นเลื่อนอ่าน -->
        <div class={"border-brand/50 bg-brand/5 flex items-end gap-2 rounded-lg border border-dashed py-1.5 ps-2.5 pe-1.5"} role="group" aria-labelledby={"botD-" + c.id}>
            <div class={"min-w-0 flex-1 " + (v2 ? "max-h-32 overflow-y-auto text-sm" : "")}>
                <!-- แบบ 2: ป้ายอยู่บรรทัดเดียวกับข้อความ ให้กล่องเตี้ยลง (เจ้าของงานสั่ง 18 ธ.ค. 2026 · ยังกินพื้นที่) -->
                <span id={"botD-" + c.id} class={"text-brand text-xs font-semibold " + (v2 ? "me-1.5 inline-flex items-center gap-1 align-baseline" : "block")}>{#if v2}<Sparkles class="size-3 self-center" aria-hidden="true" />AI แนะนำ{:else}คำตอบที่ AI แนะนำ{/if}</span>{#if v2}<span class="sr-only">:</span>{/if}
                {#if v2}<span class="whitespace-pre-line">{draft}</span>{:else}<p class="max-h-16 overflow-y-auto text-sm whitespace-pre-line">{draft}</p>{/if}
            </div>
            <!-- ลืมรหัสผ่าน: ปุ่มเปลี่ยนรหัสผ่านอยู่คู่กับร่างคำตอบ (ร่างเสนอว่าแอดมินเปลี่ยนให้ได้) แทนแถวแยกที่มีปุ่มเดียว (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
            <!-- ปุ่มเปลี่ยนรหัสผ่าน + ใช้ข้อความนี้ วางแถวเดียวกัน (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
            <div class="flex shrink-0 items-center gap-1.5">
                {#if k === "password" && !pwDone}<Button variant="outline" size="xs" class="bg-card" onclick={goPw}><KeyRound data-icon="inline-start" />เปลี่ยนรหัสผ่าน</Button>{/if}
                <Button variant="outline" size="xs" class="bg-card" onclick={useDraft}><PenLine data-icon="inline-start" />ใช้ข้อความนี้</Button>
                {#if canSend}<Button size="xs" onclick={sendNow}><Send data-icon="inline-start" />ส่งเลย</Button>{/if}
            </div>
        </div>
    {/if}
{/snippet}

{#if v3 && part === "draft"}
    <!-- แบบที่ 3 · ส่วนล่าง (ไวร์เฟรม SmartBOT): แถบคำตอบที่ AI แนะนำ เหนือช่องพิมพ์ · ปุ่ม "ไม่ใช้ร่างนี้" ซ่อนร่างของแชทนี้ -->
    {#if draftOn && !b.noDraft}
        <section class="border-brand/50 bg-brand/5 flex flex-col gap-1.5 rounded-lg border border-dashed px-3 py-2" aria-labelledby={"botD-" + c.id}>
            <p class="flex flex-wrap items-center gap-x-2 gap-y-0.5 text-xs">
                <Sparkles class="text-brand size-3.5" aria-hidden="true" /><span id={"botD-" + c.id} class="text-brand font-semibold">คำตอบที่ AI แนะนำ</span>
                <span class="text-muted-foreground">ลูกค้ายังไม่เห็นข้อความนี้ · กด "ส่งเลย" หรือ "ใช้ข้อความนี้" เพื่อแก้ก่อนส่ง</span>
            </p>
            <div class="flex flex-wrap items-end gap-2">
                <p class="bg-card max-h-20 min-w-0 flex-1 basis-72 overflow-y-auto rounded-md border px-2.5 py-1.5 text-sm whitespace-pre-line">{draft}</p>
                <span class="flex shrink-0 gap-1.5">
                    <Button variant="outline" size="sm" onclick={() => (c.bot.noDraft = true)}>ไม่ใช้ร่างนี้</Button>
                    <Button variant="outline" size="sm" class="bg-card" onclick={useDraft}><PenLine data-icon="inline-start" />ใช้ข้อความนี้</Button>
                    {#if canSend}<Button size="sm" onclick={sendNow}><Send data-icon="inline-start" />ส่งเลย</Button>{/if}
                </span>
            </div>
        </section>
    {/if}
{:else if v3}
    <!-- แบบที่ 3 · แถบสถานะใต้หัวห้องแชท (ไวร์เฟรม SmartBOT): ประโยคเดียวบอกว่าตอนนี้เป็นอย่างไร + ปุ่มหลัก + โหมด AI · ข้อมูลชุดเดิม -->
    <fieldset disabled={st.support} class="contents">
        <section class={"flex flex-wrap items-center gap-x-2.5 gap-y-1.5 border-b px-3 py-2 " + BAR[bar.tone]} aria-label="สถานะ Smart Bot ในแชทนี้">
            <span class={"bg-card grid size-8 shrink-0 place-items-center rounded-md shadow-xs " + TXT[bar.tone]} aria-hidden="true"><BarIcon class="size-4.5" /></span>
            <div class="min-w-0 flex-1 basis-64 leading-snug">
                <p class="flex flex-wrap items-center gap-x-1.5 text-sm font-semibold">{bar.title}{#if show && b.pred}<Status tone="warning">ตัวอย่างคาดการณ์</Status>{/if}</p>
                <p class="text-foreground/75 text-xs">
                    {bar.sub}{#if show && t}<span class="tabular-nums"> · สรุปโดย Smart Bot {TODAY} {t}</span>{/if}
                </p>
            </div>
            {#if failOn && !apiFixed}
                <Button variant="outline" size="sm" class="bg-card shrink-0" onclick={enableApi}><PlugZap data-icon="inline-start" />เปิดส่งผ่าน Messaging API</Button>
            {:else if show}
                {@render action()}
            {/if}
            {#if apiFixed}
                <Button variant="ghost" size="icon-xs" class="shrink-0" aria-label="ปิดข้อความแจ้ง" onclick={() => (c.bot.fail.ack = true)}><X /></Button>
            {/if}
            <!-- โหมด AI ของลูกค้านี้: วางให้เห็นและกดเลือกได้ทันที (เจ้าของงานสั่ง 17 ธ.ค. 2026: เอาออกมาเลือกข้างนอก ไม่ซ่อนในเมนู) -->
            <ToggleGroup.Root type="single" variant="outline" size="sm" class="bg-card shrink-0" aria-label="โหมด AI ของลูกค้านี้" bind:value={() => c.ai || "channel", (v) => v && setAiMode(c, v === "channel" ? null : v)}>
                <ToggleGroup.Item value="channel" class="h-7 px-2.5 text-xs" title={"ใช้ค่าของช่องทาง (ตอนนี้: " + MODE[aiChannel(c)][0] + ")"}>ใช้ค่าของช่องทาง</ToggleGroup.Item>
                {#each ["auto", "draft", "off"] as v (v)}
                    <ToggleGroup.Item value={v} class="h-7 px-2.5 text-xs">{MODE[v][0]}</ToggleGroup.Item>
                {/each}
            </ToggleGroup.Root>
        </section>
    </fieldset>
{:else if v2}
    <!-- แบบที่ 2 (ข้อเสนอ · เจ้าของงานสั่ง 17 ธ.ค. 2026: ใช้ข้อมูลเดิม ดูปุ๊บรู้เรื่อง ไม่รก)
         · หัวกล่องบรรทัดเดียว: ไอคอนตามสถานะ + เรื่องของลูกค้า (ตัวหนา) + เวลา · โหมด AI ย่อเป็นปุ่มเลือกทางขวา (เดิมเป็นแถวปุ่ม 4 ปุ่ม + ข้อความโหมดซ้ำ)
         · เนื้อหาเยื้องตรงกับข้อความหัว · ปุ่มหลักอยู่ขวาสุดแถวเดียว -->
    <section class="bg-surface-chrome rounded-xl border" aria-label="Smart Bot ของลูกค้านี้">
        {#if show}{@render toggle()}{/if}

        <!-- หัวกล่องบรรทัดเดียว: เรื่อง + "สรุปโดย Smart Bot · เวลา" ต่อท้าย · ไอคอนและปุ่มโหมดเล็กลง (เจ้าของงานสั่ง 18 ธ.ค. 2026 · ให้กินพื้นที่น้อยลง) -->
        <div class="flex items-center gap-2 px-3 py-1.5">
            <span class={"grid size-6 shrink-0 place-items-center rounded-md " + TONE[hd.tone]} aria-hidden="true"><HdIcon class="size-3.5" /></span>
            <div class="flex min-w-0 flex-1 items-center gap-1.5 leading-tight">
                <p id={"botT-" + c.id} class="max-w-[60%] shrink-0 truncate text-sm font-semibold">{hd.text}</p>
                {#if show}
                    <span class="text-muted-foreground min-w-0 truncate text-xs">· สรุปโดย Smart Bot{#if t}<span class="tabular-nums"> · {TODAY} {t}</span>{/if}</span>
                    {#if b.pred}<Status tone="warning" class="shrink-0">ตัวอย่างคาดการณ์</Status>{/if}
                {:else}
                    <span class="text-muted-foreground min-w-0 truncate text-xs">· {MODE[aiModeOf(c)][1] || "Smart Bot ไม่ตอบลูกค้าในแชทนี้"}</span>
                {/if}
            </div>
            {@render modeMenu("xs")}
        </div>

        {#if show && open}
            <div id={"botB-" + c.id} class="flex flex-col gap-1.5 px-3 pb-2 ps-11 text-xs" role="group" aria-labelledby={"botT-" + c.id}>
                {#if lead || (k === "password" && !pwDone && !draftOn)}
                    <div class="flex items-center gap-2">
                        <p class="min-w-0 flex-1 text-sm">{#if lead && k !== "bind" && !pwDone}<span class="text-muted-foreground">ส่งต่อแอดมิน · </span>{/if}{lead}</p>
                        {@render action()}
                    </div>
                {/if}
                {@render extras()}
            </div>
        {/if}
    </section>
{:else}
<section class="bg-surface-chrome rounded-xl border" aria-label="Smart Bot ของลูกค้านี้">
    {#if show}{@render toggle()}{/if}

    {@render head(true)}

    {#if show && open}
        <!-- แบบกะทัดรัด (เจ้าของงานสั่ง 17 ธ.ค. 2026): ไม่มีการ์ดซ้อน ไม่มีแถบสี · สรุป 1 แถว + ปุ่มขวา · ร่าง AI แถวเดียวพร้อมปุ่ม -->
        <div id={"botB-" + c.id} class="flex flex-col gap-1.5 border-t px-2.5 py-2 text-xs" role="group" aria-labelledby={"botT-" + c.id}>
            <div class="flex items-center gap-2">
                <p class="min-w-0 flex-1">
                    <span id={"botT-" + c.id} class="text-muted-foreground me-1 inline-flex items-center gap-1 align-middle"><ClipboardList class="size-3.5" aria-hidden="true" />สรุปโดย Smart Bot{#if t}<span class="tabular-nums"> · {TODAY} {t}</span>{/if}</span>
                    {#if b.pred}<Status tone="warning" class="me-1 align-middle">ตัวอย่างคาดการณ์</Status>{/if}
                    {#if lead}<span class="text-sm font-medium align-middle">{lead}</span>{/if}
                </p>
                {@render action()}
            </div>
            {@render extras()}
        </div>
    {/if}
</section>
{/if}

<!-- ยืนยันก่อนผูกบัญชี (ประชุม 17 ธ.ค. 2026) -->
{#if part !== "draft"}
<Dialog.Root bind:open={() => !!ask, (v) => !v && (ask = null)}>
    <Dialog.Content class="sm:max-w-md">
        <Dialog.Header>
            <Dialog.Title>ยืนยันการผูกบัญชีกับแชทนี้</Dialog.Title>
            <Dialog.Description>โปรดตรวจสอบว่าเป็นบัญชีของลูกค้ารายนี้ก่อนยืนยัน</Dialog.Description>
        </Dialog.Header>
        {#if ask}
            <div class="rounded-md border p-2.5 text-sm">
                <p class="font-medium">{ask.user.fullname}</p>
                <p class="text-muted-foreground text-xs tabular-nums">{ask.user.username} · เบอร์ {ask.user.mobile}</p>
            </div>
        {/if}
        <Dialog.Footer>
            <Button variant="outline" onclick={() => (ask = null)}>ยกเลิก</Button>
            <Button onclick={() => confirmBind()}><Link2 data-icon="inline-start" />ผูกบัญชี</Button>
        </Dialog.Footer>
    </Dialog.Content>
</Dialog.Root>

<!-- พบหลายบัญชี ⇒ เลือกบัญชีที่จะผูก (เจ้าของงานสั่ง 18 ธ.ค. 2026) · เลือกแล้วกดผูกบัญชีได้เลย (หน้าต่างนี้คือขั้นยืนยัน) · บัญชีที่ผูกกับแชทอื่นแล้วเลือกไม่ได้ -->
<Dialog.Root bind:open={() => picking, (v) => (picking = v)}>
    <Dialog.Content class="sm:max-w-md">
        <Dialog.Header>
            <Dialog.Title>เลือกบัญชีที่จะผูกกับแชทนี้</Dialog.Title>
            <Dialog.Description>พบ {pick?.length} บัญชีที่ตรงกับ{b.bind?.sent} · โปรดเลือกบัญชีของลูกค้ารายนี้ หากไม่แน่ใจ โปรดถามลูกค้าก่อน</Dialog.Description>
        </Dialog.Header>
        <RadioGroup.Root bind:value={sel} class="gap-2" aria-label="บัญชีที่พบ">
            {#each pick || [] as m (m.user.username)}
                {@const rid = "pk-" + c.id + "-" + m.user.username}
                <label
                    for={rid}
                    class={"flex items-start gap-3 rounded-md border p-2.5 text-sm transition-colors " +
                        (m.bound ? "bg-muted/50 cursor-not-allowed" : "hover:bg-accent has-data-checked:border-primary has-data-checked:bg-primary/5 cursor-pointer")}
                >
                    <RadioGroup.Item id={rid} value={m.user.username} disabled={!!m.bound} class="mt-0.5" />
                    <span class="min-w-0 flex-1">
                        <span class={"block font-medium " + (m.bound ? "text-muted-foreground" : "")}>{m.user.fullname}</span>
                        <span class="text-muted-foreground block text-xs tabular-nums">{m.user.username} · เบอร์ {m.user.mobile}</span>
                        {#if m.bound}
                            <span class="text-warning mt-1 flex items-center gap-1 text-xs"><TriangleAlert class="size-3.5 shrink-0" aria-hidden="true" />ผูกกับแชท LINE "{m.bound}" แล้ว · เลือกไม่ได้</span>
                        {/if}
                    </span>
                </label>
            {/each}
        </RadioGroup.Root>
        <Dialog.Footer class="gap-2 sm:justify-between">
            <Button variant="ghost" onclick={askFirst}><MessageSquareText data-icon="inline-start" />ไม่แน่ใจ ถามลูกค้าก่อน</Button>
            <div class="flex gap-2">
                <Button variant="outline" onclick={() => (picking = false)}>ยกเลิก</Button>
                <Button disabled={!sel} onclick={pickBind}><Link2 data-icon="inline-start" />ผูกบัญชี</Button>
            </div>
        </Dialog.Footer>
    </Dialog.Content>
</Dialog.Root>
{/if}

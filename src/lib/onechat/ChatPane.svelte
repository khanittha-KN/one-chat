<!-- ห้องแชท — การ์ด (DESIGN-SYSTEM §10.6) ตามเว็บต้นฉบับ 15 ต.ค. 2026:
     แถว 1: รูป · ชื่อลูกค้า (สีตามประเภทเคส) · ✎ แก้ชื่อ/ไอดี · ผู้รับเคส · ปิดเคส [F4] · ◫ ซ่อน/แสดงแผงลูกค้า
     แถว 2: LINE Channel · ป้ายสถานะ · ปุ่มเปลี่ยนประเภท ฝาก / ถอน / เรื่องทั่วไป · ช่องโน้ต + รายการโน้ต
     ข้อความ: วันเวลาใต้ฟอง · ช่องพิมพ์: แถบเครื่องมือ คีย์ลัด · การ์ดข้อความ · สติ๊กเกอร์ · ส่งรูปภาพ -->
<script>
    import Info from "@lucide/svelte/icons/info";
    import Check from "@lucide/svelte/icons/check";
    import { tick } from "svelte";
    import X from "@lucide/svelte/icons/x";
    import Save from "@lucide/svelte/icons/save";
    import Send from "@lucide/svelte/icons/send";
    import Pencil from "@lucide/svelte/icons/pencil";
    import ScanSearch from "@lucide/svelte/icons/scan-search";
    import StickyNote from "@lucide/svelte/icons/sticky-note";
    import UserRound from "@lucide/svelte/icons/user-round";
    import Zap from "@lucide/svelte/icons/zap";
    import CreditCard from "@lucide/svelte/icons/credit-card";
    import ImageIcon from "@lucide/svelte/icons/image";
    import PanelRightClose from "@lucide/svelte/icons/panel-right-close";
    import PanelRightOpen from "@lucide/svelte/icons/panel-right-open";
    import SettingsIcon from "@lucide/svelte/icons/settings";
    import Sparkles from "@lucide/svelte/icons/sparkles";
    import Bot from "@lucide/svelte/icons/bot";
    import * as ToggleGroup from "$lib/components/ui/toggle-group/index.js";
    import FlexMsg from "./ui/FlexMsg.svelte";
    import BotBlocks from "./BotBlocks.svelte";
    import BotCard from "./BotCard.svelte";
    import * as Card from "$lib/components/ui/card/index.js";
    import * as InputGroup from "$lib/components/ui/input-group/index.js";
    import * as Popover from "$lib/components/ui/popover/index.js";
    import { Input } from "$lib/components/ui/input/index.js";
    import { Textarea } from "$lib/components/ui/textarea/index.js";
    import { Button, buttonVariants } from "$lib/components/ui/button/index.js";
    import { Badge } from "$lib/components/ui/badge/index.js";
    import Status from "./ui/Status.svelte";
    import StickerPicker from "./StickerPicker.svelte";
    import Star from "@lucide/svelte/icons/star";
    import StickerImg from "./ui/StickerImg.svelte";
    import CustomerAvatar from "./ui/CustomerAvatar.svelte";
    import PlatformIcon from "./ui/PlatformIcon.svelte";
    import { merch, slipOf, bankOf, money, TODAY, PLATFORM, VERDICT, DAY_SHORT, userLabel, AI_MODES, BOT, BOT_NAME } from "./data.js";
    import { kindOf, TYPE_BTNS } from "./kinds.js";
    import {
        db, st, S, cur, ME, toast, closeCase, saveName, sendText, quickSend, askAcc, slipCheck,
        setType, addNote, delNote, sendQuickSet, sendImage, openSettings,
        eff, aiModeOf, aiChannel, setAiMode, loadOlder, SUPPORT_LABEL, fail,
    } from "./store.svelte.js";

    let { class: className = "" } = $props();
    const c = $derived(cur());
    const m = $derived(merch(c.merchant));
    const k = $derived(kindOf(c));
    const done = $derived(c.status === "closed");
    // แถว "คีย์ลัด" ใต้ห้องแชท = คีย์ลัดที่ติดดาวใน ตั้งค่า › คีย์ลัด (เว็บจริง 27 ต.ค. 2026 · แทนข้อความจากหน้า Announce)
    // คีย์ลัดของ Channel ที่แชทนี้ทักเข้ามา (Channel ตั้งเอง หรือใช้ของ Agent)
    const qrs = $derived(c ? eff(c.merchant).qr : []);
    const starred = $derived(qrs.map((q, i) => ({ q, i })).filter((x) => x.q.star));
    const aiMode = $derived(aiModeOf(c));
    // แบบใหม่ใช้คำทางการ (เจ้าของงานสั่ง 17 ธ.ค. 2026) · แบบปัจจุบันคงคำตาม staging
    const AI_FORMAL = { auto: ["AI ตอบอัตโนมัติ", "AI ตอบลูกค้าโดยอัตโนมัติ"], draft: ["AI ร่างคำตอบ", "แอดมินเป็นผู้ตอบลูกค้า"], off: ["ปิด AI", ""] };
    const aiOf = (v, nu = st.botNew) => {
        const x = AI_MODES.find((m) => m[0] === v);
        return nu && AI_FORMAL[v] ? [v, ...AI_FORMAL[v]] : x;
    };
    // บอทส่งข้อความอัตโนมัติไม่สำเร็จ ⇒ toast มุมขวาล่างครั้งแรกที่เปิดแชท (ภาพหน้าจริง 17 ธ.ค. 2569)
    $effect(() => {
        const f = c?.bot?.fail;
        if (f && !f.toasted) {
            f.toasted = true;
            fail("บอทส่งข้อความไม่สำเร็จ — ตรวจสอบและส่งเองจากร่างในแชท");
        }
    });

    let msgsEl = $state(null);
    let eName = $state(null);
    let eUser = $state(null);
    const escCancel = (e) => {
        if (e.key !== "Escape") return;
        e.stopPropagation();
        st.editName = false;
    };
    let imgIn = $state(null);
    // ค่าที่พิมพ์ค้างอยู่คงไว้ข้ามการสลับเคส เหมือนต้นฉบับ · อยู่ใน store ให้ปุ่ม "ขอเลขบัญชีลูกค้า" ใส่ข้อความให้ได้ (เว็บจริง 27 ต.ค. 2026)
    let note = $state("");
    let qrOpen = $state(false);

    // scrollMsgs() ของต้นฉบับ — เลื่อนลงล่างสุดหลังมีข้อความใหม่ / เลือกเคส / ปิดเคส
    $effect(() => {
        st.scrollTick;
        tick().then(() => {
            if (msgsEl) msgsEl.scrollTop = msgsEl.scrollHeight;
        });
    });

    function send() {
        if (sendText(c, st.draft)) st.draft = "";
    }
    function pickImage(e) {
        const f = e.currentTarget.files && e.currentTarget.files[0];
        e.currentTarget.value = "";
        if (!f) return;
        if (!/^image\/(jpeg|png)$/.test(f.type)) return toast("ส่งได้เฉพาะรูป JPG หรือ PNG");
        if (f.size > 10 * 1024 * 1024) return toast("รูปใหญ่เกิน 10 MB — ย่อรูปก่อนส่ง");
        sendImage(c, URL.createObjectURL(f), f.name);
    }
    const who = (x) => (x.who === "sys" ? "system" : x.by || ME);
    const toolBtn = buttonVariants({ variant: "ghost", size: "icon" });
</script>

<Card.Root id="colChat" role="region" aria-label="แชทลูกค้า" class={"m-2 min-h-0 gap-0 py-0 shadow-sm lg:m-3 " + className}>
    <Card.Header class="gap-1.5 border-b py-2 [.border-b]:pb-2">
        <!-- แถว 1: ตัวตนลูกค้า · ผู้รับเคส · ปิดเคส · ซ่อนแผงลูกค้า -->
        <div class="col-span-full flex min-w-0 flex-wrap items-center gap-2">
            <CustomerAvatar {c} class="size-8" />
            {#if st.editName}
                <!-- แก้ชื่อและยูสเซอร์ (เจ้าของงานสั่ง 23 พ.ย. 2026 ตามระบบเดิม): ชื่อ LINE เดิมอยู่บน · ชื่อ + ยูสเซอร์ + บันทึก
                     Enter บันทึก · Esc ยกเลิก · ชื่อว่าง = กลับเป็นชื่อ LINE -->
                <form
                    class="flex min-w-0 flex-1 flex-col gap-1"
                    aria-label="แก้ไขชื่อและ Username"
                    onsubmit={(e) => (e.preventDefault(), saveName(c, eName.value, eUser.value))}
                >
                    <span class="text-muted-foreground text-xs">ชื่อ LINE <b class="text-foreground">{c.lineName || c.name}</b></span>
                    <span class="flex flex-wrap items-center gap-2">
                        <Input bind:ref={eName} value={c.name} placeholder={c.lineName || c.name} aria-label="ชื่อ" class="h-8 min-w-32 flex-1" onkeydown={escCancel} />
                        <Input bind:ref={eUser} value={userLabel(c)} placeholder="Username" aria-label="Username" class="h-8 min-w-32 flex-1 tabular-nums" onkeydown={escCancel} />
                        <Button type="submit" size="sm">บันทึก</Button>
                        <Button type="button" variant="ghost" size="sm" onclick={() => (st.editName = false)}>ยกเลิก</Button>
                    </span>
                </form>
            {:else}
            <Card.Title class={"truncate text-base font-bold " + k.name}>{c.name}</Card.Title>
            {#if c.lineName && c.lineName !== c.name}<!-- ชื่อ LINE เดิม: เส้นคั่นตั้ง แล้วตามด้วยชื่อ (เว้นระยะด้วย gap · ช่องว่างท้าย span ถูกตัดทิ้งตอน render) -->
            <span class="text-muted-foreground flex shrink-0 items-center gap-2 text-xs" title="ชื่อ LINE เดิม"><span class="bg-muted-foreground/50 h-3.5 w-px" aria-hidden="true"></span><span><span class="sr-only">ชื่อ LINE เดิม </span>{c.lineName}</span></span>{/if}
            <Button
                variant="ghost"
                size="icon-sm"
                aria-label="แก้ไขชื่อและไอดีลูกค้า"
                disabled={st.support}
                title="แก้ไขชื่อและไอดีลูกค้า"
                aria-expanded={st.editName}
                onclick={async () => {
                    st.editName = !st.editName;
                    await tick();
                    eName?.focus();
                }}><Pencil /></Button
            >
            {/if}
            <span class="flex-1"></span>
            {#if c.admin && !st.editName}
                <Badge variant="secondary" data-tone="info" class="h-7 gap-1 px-2.5" title="ผู้รับเคส"><UserRound aria-hidden="true" />รับโดย {c.admin}</Badge>
            {:else if !st.editName}
                <Badge variant="secondary" class="h-7 px-2.5 font-normal">รอแอดมินรับเคส</Badge>
            {/if}
            {#if !done && !st.editName}
                <!-- ปิดได้เฉพาะคนที่รับเคสไว้ หรือเคสที่ยังไม่มีใครรับ (เว็บจริง 27 ต.ค. 2026) — เคสของแอดมินคนอื่นเปิดอ่านได้ แต่ปิดแทนไม่ได้ -->
                {@const mine = !c.admin || c.admin === ME}
                <span title={mine ? "ปิดเคส (กด F4 ก็ได้)" : c.admin + " รับผิดชอบอยู่ — ปิดแทนไม่ได้"}>
                    <Button data-tone="destructive" data-fill="solid" size="sm" disabled={!mine || st.support} aria-describedby={mine ? undefined : "closeWhy"} onclick={() => closeCase(c)}><X data-icon="inline-start" />ปิดเคส [F4]</Button>
                </span>
                {#if !mine}<span id="closeWhy" class="sr-only">{c.admin} รับผิดชอบอยู่ — ปิดแทนไม่ได้</span>{/if}
            {/if}
            <!-- ซ่อน/แสดงแผงข้อมูลลูกค้า — จอ ≥768 (tablet ขึ้นไป) ที่แผงลูกค้าอยู่ข้างห้องแชท -->
            <Button
                variant="outline"
                size="icon-sm"
                class="hidden md:inline-flex"
                aria-label="ซ่อน/แสดงแผงข้อมูลลูกค้า"
                title="ซ่อน/แสดงแผงข้อมูลลูกค้า"
                aria-pressed={!st.panelOff}
                onclick={() => (st.panelOff = !st.panelOff)}
            >
                {#if st.panelOff}<PanelRightOpen />{:else}<PanelRightClose />{/if}
            </Button>
        </div>
        <!-- แถว 2: ช่องทาง (LINE / Telegram) + Channel · ป้ายสถานะ · เปลี่ยนประเภทเคส -->
        <div class="col-span-full flex min-w-0 flex-wrap items-center gap-x-2 gap-y-1">
            <Card.Description class="oa flex min-w-0 items-center gap-1.5 text-sm" title={PLATFORM[m.platform] + " " + m.name + " (@" + m.id + ")"}>
                <PlatformIcon p={m.platform} />
                <span class="text-foreground min-w-0 truncate font-bold">{m.name} (@{m.id})</span>
            </Card.Description>
            <Badge variant="outline" class={"status " + k.badge}>{done ? "ปิดเคสแล้ว" : k.label}</Badge>
            <span class="flex-1"></span>
            {#if !done}
                <div class="flex flex-wrap gap-1" role="group" aria-label="ประเภทเคส">
                    {#each TYPE_BTNS as [t, label, on, idle] (t)}
                        <Button
                            variant="outline"
                            size="xs"
                            class={"rounded-full " + (c.type === t ? on + " font-bold" : idle)}
                            aria-pressed={c.type === t}
                            disabled={st.support}
                            onclick={() => setType(c, t)}>{#if c.type === t}<Check data-icon="inline-start" />{/if}{label}</Button
                        >
                    {/each}
                </div>
            {/if}
        </div>
        <InputGroup.Root class="col-span-full h-7">
            <InputGroup.Addon><StickyNote /></InputGroup.Addon>
            <InputGroup.Input
                id="noteIn"
                placeholder={st.support ? SUPPORT_LABEL : "เพิ่มโน้ต… พิมพ์แล้วกด Enter เพื่อบันทึก"}
                disabled={st.support}
                aria-label="เพิ่มโน้ต"
                bind:value={note}
                onkeydown={(e) => {
                    if (e.key !== "Enter") return;
                    e.preventDefault();
                    if (addNote(c, note)) note = "";
                }}
            />
        </InputGroup.Root>
        {#if c.notes && c.notes.length}
            <ul class="col-span-full flex flex-col gap-1" aria-label="โน้ตของลูกค้า">
                {#each c.notes as n, ni (ni)}
                    <li class="bg-surface-chrome flex flex-wrap items-center gap-x-2.5 gap-y-0.5 rounded-md border px-2.5 py-1 text-sm">
                        <span class="text-muted-foreground shrink-0 text-xs tabular-nums">{n.t}</span>
                        <span class="min-w-0 flex-1 basis-40 wrap-anywhere">{n.text}</span>
                        <b class="text-case-orange-fg shrink-0 text-xs">{n.by}</b>
                        <Button variant="ghost" size="icon-xs" aria-label={"ลบโน้ต " + n.text} disabled={st.support} onclick={() => delNote(c, ni)}><X /></Button>
                    </li>
                {/each}
            </ul>
        {/if}
    </Card.Header>

    {#if st.botNew && st.botV3}
        <!-- แบบที่ 3 (ไวร์เฟรม SmartBOT): แถบสถานะของบอทใต้หัวห้องแชทเสมอ -->
        {#key c.id}<BotCard {c} v3 part="bar" />{/key}
    {/if}

    {#key c.id}
        <!-- role="log" ⇒ ข้อความใหม่ถูกอ่านออกเสียง · {#key} สร้างใหม่ตอนสลับเคส จึงไม่อ่านประวัติเดิมซ้ำ -->
        <div
            class="msgs bg-chat-bg flex min-h-40 flex-1 flex-col gap-2.5 overflow-y-auto bg-(image:--chat-wallpaper) bg-cover bg-center p-3"
            bind:this={msgsEl}
            role="log"
            aria-live="polite"
            aria-label={"ข้อความแชทกับ " + c.name}
        >
            {#if c.older && c.older.length}
                <button
                    type="button"
                    class="text-muted-foreground hover:text-foreground focus-visible:ring-ring/50 self-center rounded-full border px-3 py-1 text-xs transition-colors outline-none focus-visible:ring-[3px]"
                    onclick={() => loadOlder(c)}>โหลดแชทเก่า</button
                >
            {/if}
            {#each c.msgs as x, i (i)}
                {#if x.action === "closed"}
                    <div class="closed-bar border-case-red/40 bg-case-red-bg text-case-red-fg w-full rounded-lg border px-3 py-2 text-center text-sm font-bold">
                        ปิดเคส โดย {x.by} - {DAY_SHORT} - {x.t}
                    </div>
                {:else}
                {@const mine = x.who !== "cust"}
                <div class={"m flex max-w-5/6 flex-col gap-1 " + x.who + (mine ? " items-end self-end" : " items-start self-start")}>
                    <!-- ข้อความลูกค้าไม่มีชื่อ (รู้อยู่แล้วว่าเป็นใคร) · แอดมิน/ระบบมีชื่อผู้ส่ง -->
                    {#if mine && st.botNew && x.by === BOT}
                        <!-- แบบใหม่: ชื่อผู้ส่งของบอท = ไอคอน + ชื่อเล่นบอท (Smart Bot) (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
                        <span class="who text-chat-meta inline-flex items-center gap-1 text-xs"><Bot class="size-3.5" aria-hidden="true" />{BOT_NAME} ({BOT})</span>
                    {:else if mine}<span class="who text-chat-meta text-xs">{who(x)}</span>{/if}
                    {#if x.action === "slip"}
                        <!-- รูปสลิปจริงที่ลูกค้าส่ง · กดเพื่อเปิดรูปเต็มในแท็บใหม่ -->
                        {@const sl = slipOf(x)}
                        <a
                            href={sl.src}
                            target="_blank"
                            rel="noopener"
                            class="ring-foreground/10 block w-48 overflow-hidden rounded-lg shadow-xs ring-1"
                            aria-label={"สลิปโอนเงิน " + bankOf(sl.fromBank).name + " " + money(x.amt) + " บาท — เปิดรูปเต็มในแท็บใหม่"}
                        >
                            <img src={sl.src} width={sl.w} height={sl.h} alt="" class="block h-auto w-full" />
                        </a>
                    {:else if x.action === "sticker"}
                        <!-- สติ๊กเกอร์แสดงเป็นรูปลอยไม่มีฟอง เหมือนใน LINE -->
                        <StickerImg k={x.key} class="bub size-28" />
                    {:else if x.action === "image"}
                        <a href={x.src} target="_blank" rel="noopener" class="ring-foreground/10 block max-w-56 overflow-hidden rounded-lg ring-1" aria-label={"รูปภาพ " + (x.name || "") + " — เปิดรูปเต็มในแท็บใหม่"}>
                            <img src={x.src} alt="" class="block h-auto max-h-64 w-full object-cover" />
                        </a>
                    {:else if x.action === "flex"}
                        <FlexMsg m={x} />
                    {:else if x.action === "card"}
                        <div class="bub bg-card ring-foreground/10 flex w-56 flex-col gap-1 rounded-lg p-3 text-sm shadow-xs ring-1" role="img" aria-label={"การ์ดข้อความ " + x.card}>
                            <span class="flex items-center gap-1.5 font-bold"><CreditCard class="text-brand size-4" aria-hidden="true" />{x.card}</span>
                            <span class="text-muted-foreground text-xs">{x.desc}</span>
                        </div>
                    {:else if x.who === "sys"}
                        <div class="bub bg-card dark:bg-info/20 ring-info/25 flex items-start gap-2 rounded-lg px-3 py-2 text-sm whitespace-pre-wrap ring-1 wrap-anywhere">
                            <Info class="text-info mt-0.5 size-4 shrink-0" aria-hidden="true" />{x.text}
                        </div>
                    {:else if x.who === "admin"}
                        <div class="bub bg-bubble-admin text-bubble-admin-foreground rounded-2xl px-3 py-2 text-sm whitespace-pre-wrap wrap-anywhere">{x.text}</div>
                    {:else}
                        <div class="bub bg-bubble-cust ring-foreground/10 rounded-2xl px-3 py-2 text-sm whitespace-pre-wrap shadow-xs ring-1 wrap-anywhere">{x.text}</div>
                    {/if}
                    <!-- วันเวลาใต้ฟอง (เว็บต้นฉบับ 15 ต.ค. 2026) -->
                    <span class="ts text-chat-meta text-xs tabular-nums">{TODAY} {x.t}</span>
                    {#if x.action === "slip"}
                        {#if x.checked}
                            <!-- ผลตรวจแบบสั้นใต้รูป (เว็บจริง) · กำลังตรวจ ⇒ หมุน -->
                            {@const vd = x.v ? VERDICT[x.v] : null}
                            <span class="bg-card rounded-4xl">
                                {#if vd}<Status tone={vd.tone}>ผลตรวจ: {vd.short}</Status>{:else}<Status tone="info">กำลังตรวจ…</Status>{/if}
                            </span>
                        {:else}
                            <Button size="sm" disabled={st.support} onclick={() => slipCheck(c, i)}><ScanSearch data-icon="inline-start" />ตรวจสอบสลิป</Button>
                        {/if}
                    {/if}
                </div>
                {/if}
            {/each}
        </div>
    {/key}

    <!-- relative: ปุ่มเปิด/ย่อกล่อง Smart Bot (แบบใหม่) วางชิดบนเส้นขอบนี้ -->
    <Card.Footer class="relative border-t py-2.5">
        <!-- โหมด support: ปิดทุกปุ่มและช่องพิมพ์ของส่วนล่าง (โหมด AI · คีย์ลัด · สติ๊กเกอร์ · รูป · ส่ง) -->
        <fieldset disabled={st.support} class="flex min-w-0 flex-1 flex-col items-stretch gap-2">
        <legend class="sr-only">ตอบลูกค้า</legend>
        <!-- โหมด AI ของลูกค้าคนนี้ (staging 17 ธ.ค. 2026): ซ้าย = โหมดที่ใช้อยู่ · ขวา = ตามช่องทาง / ให้ AI ตอบ / AI ช่วยร่าง / ปิด AI -->
        <!-- กรอบ Smart Bot (staging 17 ธ.ค. 2026): แถบโหมด AI + กล่องของบอท (สรุปโดยบอท · ผูกบัญชี · ส่งไม่สำเร็จ) อยู่ในกรอบเดียวกัน -->
        {#snippet modeBar(nu)}
        <div class="flex flex-wrap items-center gap-x-3 gap-y-1.5 px-2.5 py-1.5">
            <span class="flex min-w-0 flex-1 basis-48 items-center gap-1.5 text-sm">
                {#if nu}
                    <!-- แบบใหม่: ป้ายชื่อส่วนแบบเรียบ (ไม่มีวงกลมไอคอน · เจ้าของงานสั่ง 17 ธ.ค. 2026) | โหมดที่ใช้อยู่ -->
                    <span class="text-muted-foreground shrink-0 text-xs font-semibold">Smart Bot</span><span class="h-3.5 shrink-0 border-s" aria-hidden="true"></span>
                {:else}
                <Sparkles class="text-brand size-4 shrink-0" aria-hidden="true" />
                {/if}
                <span class="truncate">{aiOf(aiMode)[1]}{#if aiOf(aiMode)[2]}<span class="text-muted-foreground"> · {aiOf(aiMode)[2]}</span>{/if}{#if c.bot?.topic}<!-- เรื่องที่บอทใช้ตอบ (ภาพจริง 17 ธ.ค. 2569) --><span class="ms-2 border-s ps-2">{c.bot.topic}</span>{/if}</span>
            </span>
            <span class="flex flex-wrap items-center gap-1.5">
                <Button
                    variant="ghost"
                    size="xs"
                    class={c.ai ? "text-muted-foreground" : "font-bold"}
                    aria-pressed={!c.ai}
                    title={(nu ? "ใช้ค่าของช่องทาง" : "ตามช่องทาง") + " (" + aiOf(aiChannel(c))[1] + ")"}
                    onclick={() => setAiMode(c, null)}>{#if !c.ai}<Check data-icon="inline-start" />{/if}{nu ? "ใช้ค่าของช่องทาง" : "ตามช่องทาง"}</Button
                >
                <ToggleGroup.Root type="single" variant="outline" size="sm" aria-label="โหมด AI ของลูกค้านี้" bind:value={() => aiMode, (v) => v && setAiMode(c, v)}>
                    {#each AI_MODES as [v] (v)}
                        <ToggleGroup.Item value={v} class="h-7 px-2.5 text-xs">{aiOf(v)[1]}</ToggleGroup.Item>
                    {/each}
                </ToggleGroup.Root>
            </span>
        </div>
        {/snippet}
        <!-- กล่องบอท: แบบปัจจุบัน (BotBlocks) หรือแบบใหม่ตามประชุม 17 ธ.ค. (BotCard) · สลับเทียบได้จากเมนู ☰ -->
        {#if st.botNew}
            {#if st.botV3}
                <!-- แบบที่ 3: ส่วนล่างเหลือแค่คำตอบที่ AI แนะนำ · สถานะอยู่ใต้หัวห้องแชท -->
                {#key c.id}<BotCard {c} head={modeBar} v3 part="draft" />{/key}
            {:else}
            {#key c.id}<BotCard {c} head={modeBar} v2={st.botV2} />{/key}
            {/if}
        {:else}
            <section class="bg-surface-chrome rounded-lg border" aria-label="Smart Bot ของลูกค้านี้">
                {@render modeBar(false)}
                <BotBlocks {c} />
            </section>
        {/if}
        <!-- แบบใหม่ (ข้อเสนอ): ซ่อนแถวคีย์ลัดเมื่อยังไม่มีคีย์ลัดที่ติดดาว -->
        {#if starred.length || !st.botNew}
        <div class="quick flex flex-wrap items-center gap-1.5">
            <span class="text-muted-foreground text-xs">คีย์ลัด</span>
            {#each starred as x (x.i)}
                <Button variant="secondary" size="xs" onclick={() => sendQuickSet(c, x.i)}><Star class="fill-warning text-warning" data-icon="inline-start" aria-hidden="true" />{x.q.name}</Button>
            {:else}
                <span class="text-muted-foreground text-xs">ยังไม่มีคีย์ลัดที่ติดดาว · ติดดาวได้ที่ ตั้งค่า › คีย์ลัด</span>
            {/each}
        </div>
        {/if}
        <!-- @container: ห้องแชทแคบกว่า 28rem (tablet แนวตั้ง) ⇒ แถบเครื่องมือขึ้นบรรทัดบน ช่องพิมพ์ได้ความกว้างเต็ม -->
        <div class="@container flex flex-wrap items-end gap-2">
            <!-- แถบเครื่องมือข้อความ: ⚡ คีย์ลัด · 🎟️ ชุดสติ๊กเกอร์ (LINE) / 😊 อิโมจิ (Telegram) · 🖼️ ส่งรูปภาพ -->
            <div class="flex w-full shrink-0 items-center gap-0.5 @md:w-auto" role="toolbar" aria-label="เมนูข้อความ">
                <Popover.Root bind:open={qrOpen}>
                    <Popover.Trigger class={toolBtn} aria-label="คีย์ลัด" title="คีย์ลัด (หรือพิมพ์ / )"><Zap /></Popover.Trigger>
                    <Popover.Content align="start" side="top" class="w-80 gap-2 p-2">
                        <Popover.Header class="px-1"><Popover.Title>คีย์ลัด</Popover.Title></Popover.Header>
                        {#each qrs as q, qi (qi)}
                            <Button
                                variant="outline"
                                class="h-auto justify-start gap-2.5 px-2.5 py-2 text-left font-normal whitespace-normal"
                                onclick={() => {
                                    sendQuickSet(c, qi);
                                    qrOpen = false;
                                }}
                            >
                                <Zap class="text-brand" aria-hidden="true" />
                                <span class="flex min-w-0 flex-col">
                                    <b class="flex items-center gap-1 truncate">{#if q.star}<Star class="fill-warning text-warning size-3.5 shrink-0" aria-label="ติดดาว" />{/if}{q.name}</b>
                                    <small class="text-muted-foreground truncate text-xs">{q.items.length} รายการ · {q.items.map((it) => (it.t === "text" ? it.v : "[" + (it.t === "sticker" ? "สติ๊กเกอร์" : "รูปภาพ") + "]")).join(" / ")}</small>
                                </span>
                            </Button>
                        {:else}
                            <p class="text-muted-foreground px-1 text-sm">ยังไม่มีคีย์ลัด</p>
                            <Button variant="outline" size="sm" class="self-start" onclick={() => { qrOpen = false; openSettings("qr"); }}><SettingsIcon data-icon="inline-start" />ไปที่ตั้งค่า → คีย์ลัด</Button>
                        {/each}
                    </Popover.Content>
                </Popover.Root>
                <!-- เว็บจริง 27 ต.ค. 2026: ไม่มีปุ่มการ์ดข้อความ · LINE = ชุดสติ๊กเกอร์ · Telegram = อิโมจิ (ลูกค้า Telegram รับสติ๊กเกอร์ไม่ได้) -->
                <StickerPicker {c} />
                <input bind:this={imgIn} type="file" accept="image/jpeg,image/png" class="sr-only" tabindex="-1" aria-hidden="true" onchange={pickImage} />
                <Button variant="ghost" size="icon" aria-label="ส่งรูปภาพ" title="ส่งรูปภาพ (JPG / PNG ไม่เกิน 10 MB)" onclick={() => imgIn.click()}><ImageIcon /></Button>
            </div>
            <!-- ช่องพิมพ์ขยายสูงตามข้อความ (เจ้าของงานสั่ง 18 ธ.ค. 2026) · สูงสุด ~6 บรรทัดแล้วเลื่อนในช่อง · Enter ส่ง · Shift+Enter ขึ้นบรรทัดใหม่ -->
            <Textarea
                id="msgIn"
                rows={1}
                class="max-h-32 min-h-9 min-w-0 flex-1 resize-none py-1.5"
                placeholder={st.support ? SUPPORT_LABEL : st.botNew ? "พิมพ์ข้อความถึงลูกค้า (พิมพ์ / เพื่อเลือกคีย์ลัด)" : "พิมพ์ข้อความถึงลูกค้า · พิมพ์ / เพื่อเรียกคีย์ลัด"}
                aria-label="ข้อความ"
                bind:value={st.draft}
                onkeydown={(e) => {
                    if (e.key === "Enter" && !e.shiftKey && !e.isComposing) {
                        e.preventDefault();
                        send();
                    } else if (e.key === "/" && !st.draft) {
                        // พิมพ์ / ในช่องที่ว่างอยู่ ⇒ เปิดรายการคีย์ลัด
                        e.preventDefault();
                        qrOpen = true;
                    }
                }}
            />
            <Button disabled={!st.draft.trim()} onclick={send}><Send data-icon="inline-start" />ส่ง</Button>
        </div>
        </fieldset>
    </Card.Footer>
</Card.Root>

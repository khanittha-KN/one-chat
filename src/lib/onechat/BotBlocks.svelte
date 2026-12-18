<!-- กล่องของ Smart Bot ใต้แถบโหมด AI — หน้าตาแบบที่ใช้อยู่ตอนนี้ (ก่อนทีม Design ออกแบบใหม่ · ประชุม 17 ธ.ค. 2026)
     อ้างอิงภาพหน้าจริงในต้นแบบของ BA (15 และ 17 ธ.ค. 2569) + staging 17 ธ.ค. 2026:
       อยู่ในกรอบเดียวกับแถบโหมด AI · คั่นด้วยเส้นบน · หัวข้อ (ไอคอนฟ้า · ชื่อตัวหนา · วันเวลา) · ปุ่มเขียวทึบมีไอคอนชิดขวา
     c.bot = { pred, topic, fail: { title, note, t, draft }, summary: { t, lead, rows }, bind: { t, text, match | q } }
       fail    = กล่องแดง "ส่งข้อความอัตโนมัติไม่สำเร็จ" + การ์ด "AI แนะนำคำตอบ" (ร่างสำรองให้แอดมินส่งเอง)
       summary = "สรุปโดยบอท" + ปุ่ม ให้บอทตอบ
       bind    = "ผูกบัญชี (รอแอดมิน)" + ปุ่ม ผูกบัญชี (match = พบ 1 ราย ⇒ ผูกเลย · q = ไม่พบ/พบหลายราย ⇒ ค้นในแผงขวา)
       pred    = เคสที่ยังไม่มีภาพหน้าจริง (ต้นแบบของ BA เขียนว่า "คาดการณ์") ⇒ ติดป้ายไว้ -->
<script>
    import { openSettings } from "./store.svelte.js";
    import ClipboardList from "@lucide/svelte/icons/clipboard-list";
    import UserRound from "@lucide/svelte/icons/user-round";
    import Link2 from "@lucide/svelte/icons/link-2";
    import Play from "@lucide/svelte/icons/play";
    import CircleAlert from "@lucide/svelte/icons/circle-alert";
    import TriangleAlert from "@lucide/svelte/icons/triangle-alert";
    import Check from "@lucide/svelte/icons/check";
    import { Button } from "$lib/components/ui/button/index.js";
    import Status from "./ui/Status.svelte";
    import { TODAY } from "./data.js";
    import { db, st, bindMember, lookup, setAiMode, setView, ok, toast } from "./store.svelte.js";
    let { c } = $props();
    const b = $derived(c.bot || {});
    const BLOCK = "border-t px-2.5 pt-1.5 pb-2.5 text-xs";

    function bind() {
        const k = b.bind;
        const m = k.match && db.cases.find((x) => x.id === k.match);
        if (m) {
            bindMember(c, m);
            c.bot.bind = null;
            return;
        }
        // ไม่พบ / พบหลายราย ⇒ ค้นในแผงขวาด้วยข้อมูลที่ลูกค้าส่งมา ให้แอดมินเลือกเอง
        st.panelOff = false;
        setView("panel");
        setTimeout(() => {
            const el = document.getElementById("chkIn");
            if (el) {
                // ใส่คำค้นในช่องค้นหาของแผงขวา (ช่องผูกค่ากับตัวแปรในแผง) แล้วค้นเลย
                el.value = k.q;
                el.dispatchEvent(new Event("input", { bubbles: true }));
                el.focus();
            }
            lookup(k.q);
        }, 50);
    }
    function botReply() {
        setAiMode(c, "auto");
        c.bot.summary = null;
        c.bot.bind = null;
        ok("ให้บอทตอบลูกค้าต่อแล้ว");
    }
    function useDraft() {
        st.draft = b.fail?.draft || b.draft;
        setTimeout(() => document.getElementById("msgIn")?.focus(), 0);
    }
</script>

{#snippet head(Icon, title, t)}
    <div class="flex flex-wrap items-center gap-1.5">
        <Icon class="text-info size-3.5 shrink-0" aria-hidden="true" />
        <span class="font-bold">{title}</span>
        {#if t}<span class="text-muted-foreground tabular-nums">{TODAY} {t}</span>{/if}
        {#if b.pred}<Status tone="warning">ตัวอย่างคาดการณ์</Status>{/if}
    </div>
{/snippet}

{#if b.fail}
    <!-- ส่งอัตโนมัติไม่สำเร็จ (ภาพหน้าจริง 17 ธ.ค. 2569): หัวข้อตัวหนา · บอทหยุดตอบ + เวลา · ลิงก์ไปตั้งค่า Messaging API -->
    <div class="px-2.5 pb-2.5">
        <div class="border-destructive/50 bg-destructive/10 flex items-start gap-2 rounded-md border px-2.5 py-2 text-xs" role="alert">
            <CircleAlert class="text-destructive mt-0.5 size-3.5 shrink-0" aria-hidden="true" />
            <div class="flex min-w-0 flex-col gap-0.5">
                <p class="font-bold">{b.fail.title}</p>
                <p class="text-muted-foreground">{b.fail.note} · <span class="tabular-nums">{TODAY} {b.fail.t}</span></p>
                <p class="text-muted-foreground">
                    ถ้าต้องการให้บอทตอบโดยใช้ Messaging API
                    <button type="button" class="text-foreground font-bold underline underline-offset-2" onclick={() => openSettings("bot")}>กดที่นี่</button>
                    เพื่อตั้งค่า
                </p>
            </div>
        </div>
    </div>
{/if}

{#if b.summary}
    {@const s = b.summary}
    <div class={BLOCK} role="group" aria-label="สรุปโดยบอท">
        <div class="flex items-start gap-2">
            <div class="min-w-0 flex-1">
                {@render head(ClipboardList, "สรุปโดยบอท", s.t)}
                {#if s.lead}<p class="text-muted-foreground mt-1">{s.lead}</p>{/if}
                {#if s.rows?.length}
                    <ul class="mt-1 list-disc ps-4">
                        {#each s.rows as [k, v] (k)}
                            <li class="mb-0.5"><span class="text-muted-foreground">{k}:</span> {v}</li>
                        {/each}
                    </ul>
                {/if}
            </div>
            <Button size="xs" class="shrink-0" onclick={botReply}><Play data-icon="inline-start" />ให้บอทตอบ</Button>
        </div>
    </div>
{/if}

{#if b.bind}
    <div class={BLOCK} role="group" aria-label="ผูกบัญชี (รอแอดมิน)">
        <div class="flex items-start gap-2">
            <div class="min-w-0 flex-1">
                {@render head(UserRound, "ผูกบัญชี (รอแอดมิน)", b.bind.t)}
                <p class="mt-1">{b.bind.text}</p>
            </div>
            <Button size="xs" class="shrink-0" onclick={bind}><Link2 data-icon="inline-start" />ผูกบัญชี</Button>
        </div>
    </div>
{/if}

{#if b.draftTag && b.draft && !b.noDraft && !b.fail}
    <!-- AI แนะนำคำตอบ เมื่อบอทส่งต่อแอดมิน (ภาพหน้าจริง staging 17 ธ.ค. 2569 · เคสถอนเงิน): ป้ายเหลือง "ส่งต่อแอดมิน" · ปุ่ม ใช้ข้อความนี้ / ทิ้ง -->
    <div class="px-2.5 pb-2.5">
        <div class="bg-card flex flex-col gap-2 rounded-md border p-2.5 text-xs" role="group" aria-label="AI แนะนำคำตอบ">
            <div class="flex flex-wrap items-center gap-1.5">
                <span class="font-bold">AI แนะนำคำตอบ</span>
                <span class="bg-warning/10 text-warning inline-flex items-center gap-1 rounded-full px-2 py-0.5 font-medium"><TriangleAlert class="size-3.5 shrink-0" aria-hidden="true" />{b.draftTag}</span>
            </div>
            <p class="max-h-28 overflow-y-auto text-sm whitespace-pre-line">{b.draft}</p>
            <div class="flex items-center gap-1.5">
                <Button size="xs" onclick={useDraft}><Check data-icon="inline-start" />ใช้ข้อความนี้</Button>
                <Button variant="ghost" size="xs" onclick={() => (c.bot.noDraft = true)}>ทิ้ง</Button>
            </div>
        </div>
    </div>
{/if}

{#if b.fail?.draft}
    <!-- AI แนะนำคำตอบ (ภาพหน้าจริง 17 ธ.ค. 2569): การ์ดในกรอบ · ป้ายเหลืองบอกว่าต้องส่งเอง · ร่างยาวเลื่อนในการ์ด -->
    <div class="px-2.5 pb-2.5">
        <div class="bg-card flex flex-col gap-2 rounded-md border p-2.5 text-xs" role="group" aria-label="AI แนะนำคำตอบ">
            <div class="flex flex-wrap items-center gap-1.5">
                <span class="font-bold">AI แนะนำคำตอบ</span>
                <span class="bg-warning/10 text-warning inline-flex items-center gap-1 rounded-full px-2 py-0.5 font-medium"><TriangleAlert class="size-3.5 shrink-0" aria-hidden="true" />ส่งอัตโนมัติไม่สำเร็จ: {(b.fail.title || "").replace(/^.*?: /, "")} — ส่งเองจากร่างนี้</span>
            </div>
            <p class="max-h-28 overflow-y-auto text-sm whitespace-pre-line">{b.fail.draft}</p>
            <Button size="xs" class="self-start" onclick={useDraft}>ใช้ข้อความนี้</Button>
        </div>
    </div>
{/if}

<!-- การ์ดจากระบบ LIFF (ข้อความ Flex ของ LINE · ผู้ส่ง smartliff-bot) ตาม staging 17 ธ.ค. 2026
     สีคงที่ตามที่ลูกค้าเห็นใน LINE (พื้นขาว · หัวเทาเข้ม · ปุ่มเขียว LINE) ไม่เปลี่ยนตามธีม
     ปุ่มในการ์ดเป็นของลูกค้า แอดมินกดไม่ได้ ⇒ แสดงเป็นข้อความรูปปุ่ม ไม่ใช่ปุ่มจริง
     m.flex: login เข้าสู่ระบบสำเร็จ · credit เครดิตของคุณ (m.amt) · promo โปรโมชั่นเลื่อนซ้ายขวา (m.promos · m.total) -->
<script>
    import Gift from "@lucide/svelte/icons/gift";

    let { m } = $props();
    const baht = (v) => (v || 0).toLocaleString("en-US") + " ฿";
    const CARD = "overflow-hidden rounded-[18px] bg-white";
    const HEAD = "bg-[#333] p-3 text-center text-[19px] font-bold text-white";
    const TEXT = "text-sm text-[#666]";
    const PRI = "flex h-10 flex-1 items-center justify-center rounded-md bg-brand-accent px-3 text-base font-medium text-white";
    const SEC = "flex h-10 flex-1 items-center justify-center rounded-lg bg-brand-accent/15 text-base font-bold text-brand-accent";
</script>

{#snippet foot(sec, pri)}
    <div class="flex gap-2 p-5">
        {#if sec}<span class={SEC}>{sec}</span>{/if}
        <span class={PRI}>{pri}</span>
    </div>
{/snippet}

{#if m.flex === "promo"}
    <div class="flex max-w-[340px] gap-1.5 overflow-x-auto pb-1" role="group" aria-label="การ์ดโปรโมชั่น">
        {#each m.promos as p, i (i)}
            <div class={CARD + " w-[300px] shrink-0"}>
                {#if p.img}
                    <!-- รูปโปรโมชั่น (ตัวอย่าง) -->
                    <div class="bg-brand-accent/15 flex aspect-[20/13] items-center justify-center" aria-hidden="true"><Gift class="text-brand-accent size-16" /></div>
                {/if}
                <div class="flex flex-col gap-1 p-5">
                    <p class="text-[19px] font-bold text-[#111]">{p.title}</p>
                    <p class={TEXT}>{p.desc}</p>
                </div>
                {@render foot(null, "ดูรายละเอียด")}
            </div>
        {/each}
        <div class={CARD + " w-[300px] shrink-0"}>
            <div class="flex flex-col gap-1 p-5">
                <p class="self-start rounded-lg bg-[#eee] p-3 text-[35px] leading-none font-bold text-[#111]">{m.total}</p>
                <p class="text-[19px] font-bold text-[#111]">ดูโปรโมชั่นทั้งหมด</p>
                <p class={TEXT}>เปิดหน้ารวมโปรโมชั่นเพื่อดูรายการทั้งหมด</p>
            </div>
            {@render foot(null, "ดูทั้งหมด")}
        </div>
    </div>
{:else}
    <div class={CARD + " w-[300px] max-w-full shadow-xs"} role="group" aria-label={m.flex === "credit" ? "การ์ดเครดิตของคุณ" : "การ์ดเข้าสู่ระบบสำเร็จ"}>
        {#if m.flex === "credit"}
            <p class={HEAD}>เครดิตของคุณ</p>
            <div class="flex flex-col gap-3 p-5">
                <p class={TEXT}>ยอดเครดิตรวมของคุณ</p>
                <div class="flex items-center justify-between gap-3 rounded-xl bg-[#eee] p-3">
                    <p class={TEXT}>เครดิตหลัก</p>
                    <p class="text-brand-accent text-[22px] font-bold tabular-nums">{baht(m.amt)}</p>
                </div>
                <p class={TEXT}>ข้อมูลอัปเดตล่าสุด ณ เวลาที่ตรวจสอบ</p>
            </div>
            {@render foot("ถอนเงิน", "ฝากเงิน")}
        {:else}
            <p class={HEAD}>เข้าสู่ระบบสำเร็จ</p>
            <div class="flex flex-col gap-3 p-5">
                <p class={TEXT}>เข้าสู่ระบบเรียบร้อยแล้วค่ะ 🎉 ตอนนี้สามารถใช้งานเมนูสมาชิกได้ทันที</p>
                <p class={TEXT}>หากไม่เห็นเมนู ลองกดไอคอนเมนูที่มุมซ้ายของช่องแชทนะคะ</p>
            </div>
            {@render foot("ฝากเงิน", "ล็อบบี้เกม")}
        {/if}
    </div>
{/if}

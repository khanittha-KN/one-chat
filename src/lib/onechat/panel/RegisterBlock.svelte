<script>
    import UserPlus from "@lucide/svelte/icons/user-plus";
    import CircleCheck from "@lucide/svelte/icons/circle-check";
    import Send from "@lucide/svelte/icons/send";
    import X from "@lucide/svelte/icons/x";
    import FoldCard from "../ui/FoldCard.svelte";
    import PasswordInput from "../ui/PasswordInput.svelte";
    import * as Field from "$lib/components/ui/field/index.js";
    import * as Item from "$lib/components/ui/item/index.js";
    import { Input } from "$lib/components/ui/input/index.js";
    import * as InputGroup from "$lib/components/ui/input-group/index.js";
    import { NativeSelect, NativeSelectOption } from "$lib/components/ui/native-select/index.js";
    import { Button } from "$lib/components/ui/button/index.js";
    import TriangleAlert from "@lucide/svelte/icons/triangle-alert";
    import { BANKS, bankOf } from "../data.js";
    import { db, st, regCheck, regSubmit, regConfirm, regAskCancel, regClear, askAcc, sendReg, regValidate, MKT, refSearch, refPick, refClear, partnerLookup, NO_PERM } from "../store.svelte.js";
    let { c, look = "pill" } = $props(); // look = "row" ⇒ แถวในกลุ่มเมนูของแผงลูกค้า (ver2)
    const bad = $derived(st.regMsg && !st.regMsg.ok);
    const refRes = $derived((st.reg.refRes || []).map((id) => db.cases.find((x) => x.id === id)).filter(Boolean));
    let refOpen = $state(false);
    let refBox = $state(null);
    // แยกข้อความเป็นช่วงที่ตรง / ไม่ตรงกับคำค้น ⇒ ไฮไลต์ (แบบเดียวกับช่องค้นหาลูกค้าฝั่งซ้าย)
    function parts(text) {
        const q = st.reg.refQ.trim().toLowerCase(), t = String(text ?? "");
        if (!q) return [{ t, m: false }];
        const out = [];
        let i = 0, j;
        while ((j = t.toLowerCase().indexOf(q, i)) >= 0) {
            if (j > i) out.push({ t: t.slice(i, j), m: false });
            out.push({ t: t.slice(j, j + q.length), m: true });
            i = j + q.length;
        }
        if (i < t.length) out.push({ t: t.slice(i), m: false });
        return out;
    }
</script>

<!-- ป้ายช่องจำเป็น · ข้อความผิดใต้ช่อง -->
{#snippet req(id, label)}
    <Field.Label for={id}>{label} <span class="field-required text-destructive" aria-hidden="true">*</span></Field.Label>
{/snippet}
{#snippet hl(text)}{#each parts(text) as p, i (i)}{#if p.m}<mark class="bg-warning/30 text-foreground rounded-sm font-bold">{p.t}</mark>{:else}{p.t}{/if}{/each}{/snippet}
<svelte:document onclick={(e) => refBox && !refBox.contains(e.target) && (refOpen = false)} />
{#snippet err(key)}
    {#if st.regErr[key]}<Field.Error id={"reg" + key + "Err"}>{st.regErr[key]}</Field.Error>{/if}
{/snippet}

<!-- สมัครสมาชิก Player — ตามเว็บจริง 27 ต.ค. 2026 · ลูกค้าเก่าเป็นปุ่มในแถวบน · ลูกค้าใหม่ (ยังไม่ผูก) และหลังสมัครสำเร็จกางเป็นการ์ด
     สมัครแล้วระบบผูกสมาชิกกับแชทนี้ทันที · "ส่งข้อมูลให้ลูกค้า" กดได้หลังสมัครสำเร็จ (ส่งชื่อผู้ใช้ = เบอร์โทร และรหัสผ่าน) -->
<FoldCard {c} {look} title="สมัครสมาชิก Player" icon={UserPlus} def={!!c && !c.justReg && !c.unbound} contentClass="gap-3">
    <Field.Group class="gap-4">
        <Field.Field data-invalid={!!st.regErr.phone}>
            {@render req("regPhone", "เบอร์")}
            <Input id="regPhone" autocomplete="off" inputmode="tel" placeholder="0XXXXXXXXX" bind:value={st.reg.phone} aria-invalid={!!st.regErr.phone} onblur={() => st.reg.phone && regValidate("phone")} />
            {@render err("phone")}
        </Field.Field>
        <Field.Field data-invalid={!!st.regErr.bank}>
            {@render req("regBank", "เลือกธนาคาร")}
            <NativeSelect id="regBank" class="w-full" bind:value={st.reg.bank} aria-invalid={!!st.regErr.bank} onchange={() => regValidate("bank")}>
                <NativeSelectOption value="">เลือกธนาคาร</NativeSelectOption>
                {#each BANKS as b (b.code)}<NativeSelectOption value={b.code}>{b.name}</NativeSelectOption>{/each}
            </NativeSelect>
            {@render err("bank")}
        </Field.Field>
        <Field.Field data-invalid={!!st.regErr.no}>
            {@render req("regNo", "เลขที่บัญชี")}
            <div class="flex gap-2">
                <Input id="regNo" class="min-w-0 flex-1 tabular-nums" autocomplete="off" inputmode="numeric" placeholder="xxx-x-xxxxx-x" bind:value={st.reg.no} aria-invalid={!!st.regErr.no} onblur={() => st.reg.no && regValidate("no")} />
                <Button variant="outline" class="shrink-0" title="ตรวจว่าเลขบัญชีนี้สมัครสมาชิกไว้แล้วหรือยัง" onclick={regCheck}>Check เลข</Button>
            </div>
            {@render err("no")}
        </Field.Field>
        <Field.Field data-invalid={!!st.regErr.acct}>
            {@render req("regAcct", "ชื่อบัญชีธนาคาร")}
            <Input id="regAcct" autocomplete="off" placeholder="ใส่ชื่อบัญชีธนาคาร" bind:value={st.reg.acct} aria-invalid={!!st.regErr.acct} onblur={() => st.reg.acct && regValidate("acct")} />
            <Field.Description class="text-xs">(ชื่อ-สกุล ต้องใช้ตรงกับชื่อบัญชีที่สมัครเท่านั้น)</Field.Description>
            {@render err("acct")}
        </Field.Field>
        <Field.Field data-invalid={!!st.regErr.pass}>
            {@render req("regPass", "รหัสผ่าน")}
            <PasswordInput id="regPass" placeholder="6-30 ตัวอักษร ไม่มีช่องว่าง" bind:value={st.reg.pass} aria-invalid={!!st.regErr.pass} />
            {@render err("pass")}
        </Field.Field>
        <Field.Field data-invalid={!!st.regErr.mkt}>
            {@render req("regMkt", "ช่องทางการตลาด")}
            <NativeSelect id="regMkt" class="w-full" bind:value={st.reg.mkt} aria-invalid={!!st.regErr.mkt} onchange={() => regValidate("mkt")}>
                <NativeSelectOption value="">เลือกช่องทางการตลาด</NativeSelectOption>
                {#each MKT as m (m)}<NativeSelectOption value={m}>{m}</NativeSelectOption>{/each}
            </NativeSelect>
            {@render err("mkt")}
        </Field.Field>
        <!-- ผู้แนะนำ: ค้นหาเพื่อนที่แนะนำมา ⇒ เลือก (ช่องทางการตลาดเปลี่ยนเป็นของผู้แนะนำ เปลี่ยนกลับได้) -->
        <Field.Field data-invalid={!!st.regErr.ref}>
            <Field.Label for="regRef">ผู้แนะนำ</Field.Label>
            {#if st.reg.referrer}
                <Item.Root variant="outline" size="sm">
                    <Item.Content class="min-w-0">
                        <Item.Title class="w-full"><span class="truncate">{st.reg.referrer.username}</span></Item.Title>
                        <Item.Description class="truncate">{st.reg.referrer.name}</Item.Description>
                    </Item.Content>
                    <Item.Actions><Button variant="ghost" size="icon-sm" aria-label="เอาผู้แนะนำออก" onclick={refClear}><X /></Button></Item.Actions>
                </Item.Root>
            {:else}
                <!-- ค้นหาอัตโนมัติตั้งแต่พิมพ์ตัวแรก ไม่มีปุ่มค้นหา (ประชุม 18 ธ.ค. 2026) · หน้าตาเหมือนช่องค้นหาลูกค้าฝั่งซ้าย:
                     ไม่มีไอคอนในช่อง (เจ้าของงานสั่ง) · ผลลอยใต้ช่องไม่ดันเนื้อหา · ไฮไลต์ตัวที่ตรง · คลิกนอกช่องปิดผล (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
                <div class="relative" bind:this={refBox}>
                    <InputGroup.Root class="bg-card">
                        <InputGroup.Input
                            id="regRef"
                            type="search"
                            autocomplete="off"
                            placeholder="ค้นหาผู้แนะนำ (username / เบอร์ / ชื่อ)"
                            aria-describedby="regRefHint"
                            bind:value={st.reg.refQ}
                            oninput={() => (refSearch(true), (refOpen = !!st.reg.refQ.trim()))}
                            onkeydown={(e) => e.key === "Escape" && (refOpen = false)}
                        />
                    </InputGroup.Root>
                    <div class="bg-popover text-popover-foreground ring-foreground/10 absolute inset-x-0 top-full z-20 mt-1 max-h-72 overflow-y-auto rounded-lg p-1 shadow-md ring-1" hidden={!refOpen || !st.reg.refRes} role="group" aria-label="ผลการค้นหาผู้แนะนำ">
                        {#each refRes as m (m.id)}
                            <Item.Root size="sm" class="hover:bg-muted text-left">
                                {#snippet child({ props })}
                                    <button type="button" {...props} aria-label={"เลือกเป็นผู้แนะนำ: " + m.user.username} onclick={() => ((refOpen = false), refPick(m.id))}>
                                        <Item.Content class="min-w-0">
                                            <Item.Title><span class="min-w-0 truncate">{@render hl(m.user.username)}</span></Item.Title>
                                            <Item.Description>{@render hl(m.user.fullname)} · <span class="tabular-nums">{@render hl(m.user.mobile)}</span></Item.Description>
                                        </Item.Content>
                                    </button>
                                {/snippet}
                            </Item.Root>
                        {:else}
                            <p class="text-muted-foreground px-3 py-2 text-sm">ไม่พบสมาชิก</p>
                        {/each}
                    </div>
                </div>
                <p id="regRefHint" class="sr-only" role="status">{refOpen && st.reg.refRes ? (refRes.length ? "พบ " + refRes.length + " รายการ" : "ไม่พบสมาชิก") : ""}</p>
                {@render err("ref")}
            {/if}
        </Field.Field>
        <Field.Field data-invalid={!!(st.regErr.partner || st.reg.partnerErr)}>
            <Field.Label for="regPartner">รหัสพันธมิตร</Field.Label>
            <div class="flex gap-2">
                <Input id="regPartner" class="min-w-0 flex-1 tabular-nums" autocomplete="off" inputmode="numeric" placeholder="ตัวเลข" bind:value={st.reg.partner} />
                <Button variant="outline" class="shrink-0" onclick={partnerLookup}>ดูชื่อ</Button>
            </div>
            {#if st.reg.partnerName}<p class="text-success flex items-center gap-1.5 text-sm" role="status"><CircleCheck class="size-4" aria-hidden="true" />พันธมิตร: {st.reg.partnerName}</p>{/if}
            {#if st.reg.partnerErr || st.regErr.partner}<Field.Error>{st.reg.partnerErr || st.regErr.partner}</Field.Error>{/if}
        </Field.Field>
    </Field.Group>
    {#if st.regMsg}
        {#if bad}<Field.Error>{st.regMsg.text}</Field.Error>
        {:else}<p class="text-success flex items-center gap-1.5 text-sm" role="status"><CircleCheck class="size-4 shrink-0" aria-hidden="true" />{st.regMsg.text}</p>{/if}
    {/if}
    {#if st.regAsk}
        <!-- ขั้นยืนยันก่อนสมัครจริง (เว็บจริง 18 พ.ย. 2026) -->
        <div class="border-warning/40 bg-warning/5 flex flex-col gap-2 rounded-lg border p-3" role="alertdialog" aria-labelledby="rgT">
            <p id="rgT" class="flex items-center gap-1.5 text-sm font-bold"><TriangleAlert class="text-warning size-4" aria-hidden="true" />ยืนยันสมัครสมาชิก?</p>
            <dl class="grid grid-cols-[auto_1fr] gap-x-3 gap-y-0.5 text-sm">
                <dt class="text-muted-foreground">เบอร์</dt><dd class="tabular-nums">{st.reg.phone}</dd>
                <dt class="text-muted-foreground">ธนาคาร</dt><dd>{bankOf(st.reg.bank).name}</dd>
                <dt class="text-muted-foreground">เลขที่บัญชี</dt><dd class="tabular-nums">{st.reg.no}</dd>
                <dt class="text-muted-foreground">ชื่อบัญชี</dt><dd>{st.reg.acct}</dd>
            </dl>
            {#if c}<p class="text-muted-foreground text-xs">สมัครแล้วระบบจะผูกสมาชิกกับแชทนี้ทันที</p>{/if}
            <div class="flex gap-2 *:flex-1">
                <Button size="sm" onclick={() => regConfirm(c)}><UserPlus data-icon="inline-start" />ยืนยันสมัครสมาชิก</Button>
                <Button variant="outline" size="sm" onclick={regAskCancel}>ยกเลิก</Button>
            </div>
        </div>
    {:else}
        <div class="flex gap-2 *:flex-1">
            <!-- ล้างฟอร์มซ้าย · สมัครสมาชิกขวา (เจ้าของงานสั่ง 18 ธ.ค. 2026) -->
            <Button variant="outline" onclick={regClear}>ล้างฟอร์ม</Button>
            <Button disabled={st.support} onclick={() => regSubmit(c)}><UserPlus data-icon="inline-start" />สมัครสมาชิก</Button>
        </div>
    {/if}
    {#if c}
        <Button variant="secondary" title="ใส่ข้อความขอเลขบัญชีในช่องพิมพ์ แล้วกดส่งเอง" onclick={() => askAcc(c)}>ขอเลขบัญชีลูกค้า</Button>
        {#if st.support}<p class="text-muted-foreground text-xs">{NO_PERM}</p>{/if}
        <Field.Field>
            <Button disabled={!c.lastReg || st.support} title="ส่งชื่อผู้ใช้ (เบอร์โทร) และรหัสผ่านของสมาชิกที่เพิ่งสมัครให้ลูกค้าในแชทนี้" onclick={() => sendReg(c)}><Send data-icon="inline-start" />ส่งข้อมูลให้ลูกค้า</Button>
            {#if !c.lastReg}<Field.Description class="text-xs">กดได้หลังสมัครสมาชิกสำเร็จ</Field.Description>{/if}
        </Field.Field>
    {/if}
    {#if !c && st.support}<p class="text-muted-foreground text-xs">{NO_PERM}</p>{/if}
</FoldCard>

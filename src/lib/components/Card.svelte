<script lang="ts">
    type Card = {
        name: string;
        description: string;
        damage: number;
        healing: number;
        cost: number;
        chakraRecovery?: number;
        legendary?: boolean;
        doubleDamage?: boolean;
        curseDamage?: number;
        chakraLimit?: number;
        damageReduction?: number;
    };
    export let card: Card;
    export let deck: string;
    export let multiplier = 1;
    export let compact = false;
    // O nome da carta determina o arquivo, inclusive para cartas compartilhadas.
    $: image = '/images/cards/' + card.name.toLowerCase().replace(/[^a-z0-9 ]/g, '').replace(/ +/g, '-') + '.webp';
</script>

<article class="illustrated-card" class:legendary={card.legendary} class:compact class:jiraiya={deck === 'Jiraiya'} class:tsunade={deck === 'Tsunade'} class:orochimaru={deck === 'Orochimaru'}>
    <header><h3>{card.name}</h3><span class="cost" title="Chakra cost">{card.cost}</span></header>
    {#if card.legendary}<div class="rarity">★ LEGENDARY ★</div>{/if}
    <img src={image} alt={card.name} />
    <div class="effects">
        {#if card.damage}<span>Damage: {card.damage * multiplier}</span>{/if}
        {#if card.healing}<span>Heal: +{card.healing}</span>{/if}
        {#if card.chakraRecovery}<span>Chakra: +{card.chakraRecovery}</span>{/if}
        {#if card.doubleDamage}<span>Double damage this turn</span>{/if}
        {#if card.curseDamage}<span>Curse: {card.curseDamage} HP per chakra spent next turn</span>{/if}
        {#if card.chakraLimit !== undefined}<span>Next turn: max {card.chakraLimit} starting chakra</span>{/if}
        {#if card.damageReduction}<span>Protection: {card.damageReduction}% next opponent turn</span>{/if}
    </div>
    <p>{card.description}</p>
    <slot />
</article>

<style>
    .illustrated-card { --accent: #b88642; display:flex; flex-direction:column; gap:4px; min-width:0; padding:7px; border:2px solid var(--accent); border-radius:8px; background:#382318; color:#f5dfb5; box-sizing:border-box; text-align:center; }
    .jiraiya { --accent:#b56b45; background:#40241e; }
    .tsunade { --accent:#78a77c; background:#20382b; }
    .orochimaru { --accent:#a18ac4; background:#30243e; }
    .legendary { border-color:#e7c34d; box-shadow:0 0 10px #d4af3755; }
    header { display:flex; align-items:center; justify-content:space-between; gap:4px; min-height:34px; }
    h3 { font-size:14px; line-height:1.15; margin:0; color:#f4c879; flex:1; overflow-wrap:anywhere; }
    .cost { background:#17466b; border:1px solid #87c6f7; border-radius:50%; width:24px; height:24px; display:grid; place-items:center; flex-shrink:0; font-weight:bold; }
    .rarity { font-size:10px; color:#f4d477; font-weight:bold; }
    img { display:block; width:100%; height:clamp(90px, 16vh, 155px); object-fit:cover; object-position:center; border-radius:4px; }
    .effects { display:flex; flex-wrap:wrap; justify-content:center; gap:3px 7px; font-size:12px; font-weight:bold; }
    p { font-size:11px; line-height:1.25; margin:2px 0 5px; }
    .illustrated-card :global(button) { margin-top:auto; width:100%; }
    .compact { width:100%; padding:5px; }
    .compact img { height:clamp(70px, 12vh, 110px); }
    .compact h3 { font-size:12px; }
    .compact .effects, .compact p { font-size:10px; }
    @media (max-height:720px) and (min-width:901px) { img { height:85px; } .compact img { height:70px; } }
</style>

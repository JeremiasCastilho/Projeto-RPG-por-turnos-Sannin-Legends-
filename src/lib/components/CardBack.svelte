<script lang="ts">
    export let name: string;
    export let remaining: number;
</script>

<div class="deck" class:empty={remaining === 0}>
    <img src={'/images/card-backs/' + name.toLowerCase() + '.webp'} alt={'Card back: ' + name} />
    <div class="counter"><strong>DECK</strong><span>{remaining}</span><small>Cards remaining</small></div>
</div>

<style>
    .deck { position: relative; width: 100%; max-width: 145px; border-radius: 8px; overflow: hidden; border: 1px solid #b88642; box-shadow: 4px 4px #805b39; }
    img { display: block; width: 100%; height: auto; }
    .counter { position: absolute; bottom: 0; left: 0; right: 0; display: flex; flex-direction: column; align-items: center; padding: 7px; background: rgba(20, 12, 8, .92); color: #f0d6a5; }
    span { font-size: 25px; font-weight: bold; }
    small { font-size: 11px; }
    .empty img { opacity: .25; }
</style>

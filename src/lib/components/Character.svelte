<script lang="ts">
    export let name: string;
</script>

<img class="portrait" src={'/images/characters/' + name.toLowerCase() + '.webp'} alt={name} />

<style>
    .portrait {
        display: block;
        width: 100%;
        height: clamp(100px, 12vw, 165px);
        object-fit: cover;
        object-position: center 28%;
        border: 1px solid #b88642;
        border-radius: 8px;
        box-sizing: border-box;
    }
</style>

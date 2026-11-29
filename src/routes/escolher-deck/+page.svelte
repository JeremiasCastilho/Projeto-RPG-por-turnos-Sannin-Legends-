<script lang="ts">
    // Permite navegar para outra página após a escolha do personagem.
    import { goto } from '$app/navigation';
    import "../../styles/menu.css";

    // Armazena o personagem selecionado pelo jogador.
    let selectedDeck: string = "Jiraiya";

    // Encaminha o jogador para a batalha utilizando o deck escolhido.
    function chooseDeck(): void {
        goto('/jogar?deck=' + selectedDeck);
    }
</script>

<div class="fundo-menu">
    <div class="conteudo-menu">

        <img
            class="emblema-sannin"
            src="/images/sannin.png"
            alt="Sannin emblem"
        />

        <h1>CHOOSE YOUR SANNIN</h1>

        <!-- Apresenta as opções de personagens disponíveis para seleção. -->
        <section class="botoes-menu">

            <!-- Seleciona o deck de Jiraiya. -->
            <button
                class="botao-menu"
                on:click={() => selectedDeck = "Jiraiya"}
            >
                JIRAIYA
            </button>

            <!-- Seleciona o deck de Tsunade. -->
            <button
                class="botao-menu"
                on:click={() => selectedDeck = "Tsunade"}
            >
                TSUNADE
            </button>

            <!-- Seleciona o deck de Orochimaru. -->
            <button
                class="botao-menu"
                on:click={() => selectedDeck = "Orochimaru"}
            >
                OROCHIMARU
            </button>

        </section>

        <!-- Exibe o personagem escolhido pelo jogador. -->
        <h2>Selected: {selectedDeck}</h2>

        <!-- Agrupa as opções para iniciar a batalha ou retornar ao menu. -->
        <section class="botoes-menu">

            <button class="botao-menu" on:click={chooseDeck}>
                START BATTLE
            </button>

            <a href="/" class="botao-menu">
                BACK TO MENU
            </a>

        </section>

    </div>
</div>
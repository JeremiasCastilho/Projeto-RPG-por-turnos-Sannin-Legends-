<script lang="ts">
    import { page } from '$app/stores';

    // Define os nomes dos personagens disponíveis.
    type DeckName = "Jiraiya" | "Tsunade" | "Orochimaru";

    // Define as características de cada carta.
    type Card = {
        name: string;
        description: string;
        damage: number;
        healing: number;
        cost: number;
    };

    // Define as informações de cada participante.
    type Player = {
        name: DeckName;
        hp: number;
        chakra: number;
        hand: Card[];
        drawPile: Card[];
    };

    // Armazena os baralhos dos personagens.
    const decks: Record<DeckName, Card[]> = {
        Jiraiya: [
            {
                name: "Rasengan",
                description: "A powerful chakra attack.",
                damage: 20,
                healing: 0,
                cost: 1
            },
            {
                name: "Fire Style",
                description: "Burn the opponent.",
                damage: 25,
                healing: 0,
                cost: 1
            },
            {
                name: "Sage Mode",
                description: "Recover some health.",
                damage: 0,
                healing: 20,
                cost: 2
            },
            {
                name: "Gamabunta",
                description: "Summon the giant toad.",
                damage: 35,
                healing: 0,
                cost: 3
            }
        ],

        Tsunade: [
            {
                name: "Monster Strength",
                description: "A devastating punch.",
                damage: 25,
                healing: 0,
                cost: 1
            },
            {
                name: "Medical Ninjutsu",
                description: "Restore your health.",
                damage: 0,
                healing: 25,
                cost: 2
            },
            {
                name: "Chakra Punch",
                description: "A powerful physical attack.",
                damage: 30,
                healing: 0,
                cost: 2
            },
            {
                name: "Katsuyu",
                description: "Summon the giant slug.",
                damage: 0,
                healing: 35,
                cost: 3
            }
        ],

        Orochimaru: [
            {
                name: "Snake Attack",
                description: "Attack with snakes.",
                damage: 20,
                healing: 0,
                cost: 1
            },
            {
                name: "Kusanagi",
                description: "A dangerous technique with sword.",
                damage: 25,
                healing: 0,
                cost: 2
            },
            {
                name: "Reanimation",
                description: "Use forbidden techniques.",
                damage: 25,
                healing: 0,
                cost: 2
            },
            {
                name: "Manda",
                description: "Summon the giant snake.",
                damage: 35,
                healing: 0,
                cost: 3
            }
        ]
    };

    // Guarda o personagem escolhido pelo jogador.
    let selectedDeck: DeckName = "Jiraiya";

    // Cria o participante controlado pelo jogador.
    let player: Player = {
        name: "Jiraiya",
        hp: 100,
        chakra: 3,
        hand: [],
        drawPile: []
    };

    // Cria o participante adversário.
    let enemy: Player = {
        name: "Orochimaru",
        hp: 100,
        chakra: 3,
        hand: [],
        drawPile: []
    };

    // Controla o andamento da partida.
    let gameOver: boolean = false;

    // Guarda a mensagem exibida durante a batalha.
    let message: string = "Get ready for battle!";

    // Prepara os participantes e distribui as cartas.
    function startGame(): void {

        // Atualiza o personagem escolhido pelo jogador.
        player.name = selectedDeck;

        // Reinicia os atributos do jogador.
        player.hp = 100;
        player.chakra = 3;

        // Reinicia os atributos do inimigo.
        enemy.hp = 100;
        enemy.chakra = 3;

        // Cria uma cópia do deck escolhido e embaralha as cartas.
        const shuffledDeck: Card[] = [...decks[selectedDeck]]
            .sort(() => Math.random() - 0.5);

        // Separa três cartas para a mão inicial.
        player.hand = shuffledDeck.slice(0, 3);

        // Guarda as cartas restantes.
        player.drawPile = shuffledDeck.slice(3);

        // Limpa as cartas do inimigo por enquanto.
        enemy.hand = [];
        enemy.drawPile = [];

        // Atualiza o estado da partida.
        gameOver = false;

        // Exibe a mensagem inicial.
        message = "Battle started! Choose your card.";
    }

    // Recupera o personagem escolhido na página anterior.
    $: {
        const deck = $page.url.searchParams.get('deck');

        if (
            deck === "Jiraiya" ||
            deck === "Tsunade" ||
            deck === "Orochimaru"
        ) {
            selectedDeck = deck;
            startGame();
        }
    }

    // Verifica se existe alguma carta que o jogador consegue utilizar.
    function hasPlayableCard(): boolean {
        return player.hand.some(card => player.chakra >= card.cost);
    }

    // Executa a jogada do jogador utilizando a carta selecionada.
    function playCard(index: number): void {

        // Impede a jogada se a partida terminou ou falta chakra.
        if (gameOver || player.chakra < player.hand[index].cost) {
            return;
        }

        // Obtém a carta escolhida.
        const card: Card = player.hand[index];

        // Aplica o dano ao inimigo.
        enemy.hp = Math.max(0, enemy.hp - card.damage);

        // Recupera a vida do jogador.
        player.hp = Math.min(100, player.hp + card.healing);

        // Desconta o chakra utilizado.
        player.chakra -= card.cost;

        // Informa qual carta foi utilizada.
        message = card.name + " used!";

        // Remove a carta utilizada da mão.
        player.hand = player.hand.filter((_, cardIndex) => cardIndex !== index);

        // Verifica se existem cartas para comprar.
        if (player.drawPile.length > 0) {

            // Adiciona uma nova carta à mão.
            player.hand = [...player.hand, player.drawPile[0]];

            // Remove a carta comprada do monte.
            player.drawPile = player.drawPile.slice(1);
        }

        // Verifica se o inimigo foi derrotado.
        if (enemy.hp <= 0) {
            message = "Victory! You won the battle!";
            gameOver = true;
            return;
        }

        // Executa o contra-ataque do adversário.
        enemyAttack();
    }

    // Executa o contra-ataque do adversário.
    function enemyAttack(): void {

        // Calcula um dano aleatório entre 10 e 20.
        const enemyDamage: number =
            Math.floor(Math.random() * 11) + 10;

        // Aplica o dano ao jogador.
        player.hp = Math.max(0, player.hp - enemyDamage);

        // Verifica se o jogador foi derrotado.
        if (player.hp <= 0) {
            message = "Defeat! Your opponent won!";
            gameOver = true;
            return;
        }

        // Recupera 1 ponto de chakra.
        player.chakra = Math.min(3, player.chakra + 1);

        // Informa o resultado do contra-ataque.
        message = "Opponent attacked for " +
            enemyDamage + " damage! Your turn.";
    }

    // Passa o turno quando não existe carta utilizável.
    function passTurn(): void {

        // Informa que o jogador precisou passar o turno.
        message = "Not enough chakra! Your turn was skipped.";

        // Executa o contra-ataque do adversário.
        enemyAttack();
    }
</script>

<div class="fundo-menu battle-page">

    <div class="battle-container">

        <h1>LEGENDARY SANNIN</h1>

        <!-- Exibe as informações de vida e chakra dos participantes. -->
        <div class="battle-status">

            <div class="fighter">
                <h2>{player.name}</h2>

                <p>Player HP: {player.hp}/100</p>

                <div class="health-bar">
                    <div
                        class="health-fill player-health"
                        style="width: {player.hp}%"
                    ></div>
                </div>

                <p>Chakra: {player.chakra}/3</p>
            </div>

            <div class="fighter">
                <h2>Opponent</h2>

                <p>Enemy HP: {enemy.hp}/100</p>

                <div class="health-bar">
                    <div
                        class="health-fill enemy-health"
                        style="width: {enemy.hp}%"
                    ></div>
                </div>
            </div>

        </div>

        <h2>Your Cards</h2>

        <!-- Mostra quantas cartas ainda estão disponíveis para compra. -->
        <p>Cards remaining in deck: {player.drawPile.length}</p>

        <!-- Percorre as cartas da mão e apresenta seus atributos. -->
        <div class="card-list">
            {#each player.hand as card, index}
                <div class="game-card">
                    <h3>{card.name}</h3>
                    <p>{card.description}</p>
                    <p>Damage: {card.damage}</p>
                    <p>Healing: {card.healing}</p>
                    <p>Chakra Cost: {card.cost}</p>

                    <!-- Executa a jogada com a carta selecionada. -->
                    <button
                        on:click={() => playCard(index)}
                        disabled={gameOver || player.chakra < card.cost}
                    >
                        USE CARD
                    </button>
                </div>
            {/each}
        </div>

        <!-- Permite passar o turno quando nenhuma carta pode ser utilizada. -->
        {#if player.hand.length > 0 && !hasPlayableCard() && !gameOver}
            <button on:click={passTurn}>
                PASS TURN
            </button>
        {/if}

        <!-- Informa quando não existem mais cartas disponíveis na mão. -->
        {#if player.hand.length === 0}
            <p>No cards left in your hand!</p>
        {/if}

        <!-- Exibe as mensagens de andamento da batalha. -->
        <div class="battle-message">
            <p>{message}</p>
        </div>

        <!-- Mostra a opção de iniciar outra partida quando termina. -->
        {#if gameOver}
            <button on:click={startGame}>
                PLAY AGAIN
            </button>
        {/if}

        <!-- Permite retornar à página inicial do jogo. -->
        <a class="menu" href="/">
            BACK TO MENU
        </a>

    </div>

</div>

<script lang="ts">
    import CardView from "$lib/components/Card.svelte";
    import Character from "$lib/components/Character.svelte";
    import CardBack from "$lib/components/CardBack.svelte";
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
        chakraRecovery?: number;
        legendary?: boolean;
        doubleDamage?: boolean;
        curseDamage?: number;
        chakraLimit?: number;
        damageReduction?: number;
    };

    // Define as informações de cada participante.
    type Player = {
        name: DeckName;
        hp: number;
        chakra: number;
        hand: Card[];
        drawPile: Card[];
        usedCards: Card[];
        damageMultiplier: number;
        curseDamage: number;
        chakraLimit: number;
        damageReduction: number;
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
                cost: 3,
                legendary: true
            },
            {
                name: "Toad Oil Flame Bullet",
                description: "A powerful combination of fire and oil.",
                damage: 25,
                healing: 0,
                cost: 2
            },
            {
                name: "Needle Jizo",
                description: "Attack with hardened hair.",
                damage: 10,
                healing: 10,
                cost: 1
            },
            {
                name: "Chakra Concentration",
                description: "Concentrate your energy to restore chakra.",
                damage: 0,
                healing: 0,
                cost: 1,
                chakraRecovery: 3
            },
            {
                name: "Sage Art: Giant Rasengan",
                description: "Deals 90 damage to the opponent.",
                damage: 90,
                healing: 0,
                cost: 3,
                legendary: true
            },
            {
                name: "Wild Lion's Mane",
                description: "Attack with hardened hair.",
                damage: 35,
                healing: 0,
                cost: 2
            },
            {
                name: "Demonic Illusion: Frog Song",
                description: "Limit starting chakra next turn.",
                damage: 40,
                healing: 0,
                cost: 3,
                legendary: true,
                chakraLimit: 1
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
                cost: 3,
                legendary: true
            },
            {
                name: "Heavenly Foot of Pain",
                description: "A devastating chakra-enhanced kick.",
                damage: 35,
                healing: 0,
                cost: 2
            },
            {
                name: "Cherry Blossom Impact",
                description: "Strike with immense physical strength.",
                damage: 30,
                healing: 0,
                cost: 2
            },
            {
                name: "Chakra Concentration",
                description: "Concentrate your energy to restore chakra.",
                damage: 0,
                healing: 0,
                cost: 1,
                chakraRecovery: 3
            },
            {
                name: "Strength of a Hundred Seal",
                description: "Restore chakra and health. Double damage until your turn ends.",
                damage: 0,
                healing: 50,
                cost: 3,
                legendary: true,
                chakraRecovery: 3,
                doubleDamage: true
            },
            {
                name: "Chakra Scalpel",
                description: "Attack and restore health.",
                damage: 20,
                healing: 15,
                cost: 2
            },
            {
                name: "Creation Rebirth",
                description: "Regenerate and resist attacks.",
                damage: 0,
                healing: 60,
                cost: 3,
                legendary: true,
                damageReduction: 50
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
                cost: 3,
                legendary: true
            },
            {
                name: "Hidden Shadow Snakes",
                description: "Launch a surprise attack with snakes.",
                damage: 15,
                healing: 0,
                cost: 1
            },
            {
                name: "Oral Rebirth",
                description: "Recover health using a forbidden technique.",
                damage: 0,
                healing: 25,
                cost: 2
            },
            {
                name: "Chakra Concentration",
                description: "Concentrate your energy to restore chakra.",
                damage: 0,
                healing: 0,
                cost: 1,
                chakraRecovery: 3
            },
            {
                name: "Forbidden Curse Seal",
                description: "Opponent loses 30 HP per chakra spent during their next turn.",
                damage: 0,
                healing: 0,
                cost: 3,
                legendary: true,
                curseDamage: 30
            },
            {
                name: "Many Hidden Shadow Snake Hands",
                description: "Unleash multiple snakes.",
                damage: 30,
                healing: 0,
                cost: 2
            },
            {
                name: "Eight Branches Technique",
                description: "Transform into the eight-headed serpent.",
                damage: 50,
                healing: 30,
                cost: 3,
                legendary: true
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
        drawPile: [],
        usedCards: [],
        damageMultiplier: 1,
        curseDamage: 0,
        chakraLimit: 3,
        damageReduction: 0
    };

    // Cria o participante adversário.
    let enemy: Player = {
        name: "Orochimaru",
        hp: 100,
        chakra: 3,
        hand: [],
        drawPile: [],
        usedCards: [],
        damageMultiplier: 1,
        curseDamage: 0,
        chakraLimit: 3,
        damageReduction: 0
    };

    // Controla o andamento da partida.
    let gameOver: boolean = false;
    let openDiscard: "player" | "enemy" | null = null;

    // Guarda a mensagem exibida durante a batalha.
    let message: string = "Get ready for battle!";
    let newPlayerTurn: boolean = true;

    // Sorteia um personagem diferente do escolhido pelo jogador.
    function chooseEnemyDeck(chosenDeck: DeckName): DeckName {
        const availableDecks: DeckName[] = ["Jiraiya", "Tsunade", "Orochimaru"];
        const options = availableDecks.filter((deck) => deck !== chosenDeck);
        const index = Math.floor(Math.random() * options.length);
        return options[index];
    }

    // Cria duas cópias de cada carta comum e apenas uma de cada lendária.
    function buildDeck(deckName: DeckName): Card[] {
        const expandedDeck: Card[] = [];

        for (const card of decks[deckName]) {
            expandedDeck.push({ ...card });

            if (!card.legendary) {
                expandedDeck.push({ ...card });
            }
        }

        return expandedDeck;
    }

    // Prepara os participantes e distribui as cartas.
    function startGame(): void {

        // Atualiza o personagem escolhido pelo jogador.
        player.name = selectedDeck;

        // Reinicia os atributos do jogador.
        player.hp = 100;
        player.usedCards = [];
        enemy.usedCards = [];
        openDiscard = null;
        player.chakra = 3;

        // Reinicia os atributos do inimigo.
        enemy.hp = 100;
        enemy.chakra = 3;
        player.damageMultiplier = enemy.damageMultiplier = 1;
        player.curseDamage = enemy.curseDamage = 0;
        player.chakraLimit = enemy.chakraLimit = 3;
        player.damageReduction = enemy.damageReduction = 0;

        // Cria uma cópia do deck escolhido e embaralha as cartas.
        const shuffledDeck: Card[] = buildDeck(selectedDeck)
            .sort(() => Math.random() - 0.5);

        // Separa quatro cartas para a mão inicial.
        player.hand = shuffledDeck.slice(0, 4);

        // Guarda as cartas restantes.
        player.drawPile = shuffledDeck.slice(4);

        // Sorteia e prepara um deck independente para o adversário.
        enemy.name = chooseEnemyDeck(selectedDeck);
        const shuffledEnemyDeck: Card[] = buildDeck(enemy.name)
            .sort(() => Math.random() - 0.5);
        enemy.hand = shuffledEnemyDeck.slice(0, 4);
        enemy.drawPile = shuffledEnemyDeck.slice(4);

        // Atualiza o estado da partida.
        gameOver = false;

        // Exibe a mensagem inicial.
        message = "Battle started! Choose your card.";
        newPlayerTurn = true;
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

    // Aplica as mesmas regras de cartas aos dois participantes.
    function useCard(actor: Player, target: Player, index: number): string {
        const card = actor.hand[index];
        actor.chakra -= card.cost;
        actor.usedCards = [...actor.usedCards, card];
        actor.hand = actor.hand.filter((_, i) => i !== index);
        const penalty = actor.curseDamage * card.cost;
        actor.hp = Math.max(0, actor.hp - penalty);
        let result = card.name + " (" + card.cost + " chakra)";
        if (penalty > 0) result += " | Curse: -" + penalty + " HP";
        // A maldição é aplicada antes dos efeitos da carta.
        if (actor.hp === 0) return result + " | Effect cancelled";
        const damage = Math.ceil(card.damage * actor.damageMultiplier * (100 - target.damageReduction) / 100);
        const actualDamage = Math.min(target.hp, damage);
        const actualHealing = Math.min(100 - actor.hp, card.healing);
        const actualRecovery = Math.min(3 - actor.chakra, card.chakraRecovery ?? 0);
        target.hp = Math.max(0, target.hp - damage);
        actor.hp = Math.min(100, actor.hp + card.healing);
        actor.chakra = Math.min(3, actor.chakra + (card.chakraRecovery ?? 0));
        if (card.doubleDamage) actor.damageMultiplier = 2;
        if (card.curseDamage) target.curseDamage = card.curseDamage;
        if (card.chakraLimit !== undefined) target.chakraLimit = card.chakraLimit;
        if (card.damageReduction) actor.damageReduction = card.damageReduction;
        if (actor.drawPile.length > 0) {
            actor.hand = [...actor.hand, actor.drawPile[0]];
            actor.drawPile = actor.drawPile.slice(1);
        }
        if (actualDamage > 0) result += " | Damage: " + actualDamage;
        if (actualHealing > 0) result += " | Heal: +" + actualHealing + " HP";
        if (actualRecovery > 0) result += " | Chakra: +" + actualRecovery;
        if (card.doubleDamage) result += " | Double damage this turn";
        if (card.curseDamage) result += " | Curse: " + card.curseDamage + " HP per chakra next turn";
        if (card.chakraLimit !== undefined) result += " | Next turn starts with at most " + card.chakraLimit + " chakra";
        if (card.damageReduction) result += " | Protection: " + card.damageReduction + "% next opponent turn";
        return result;
    }

    function checkDefeat(): void {
        if (player.hp === 0 || enemy.hp === 0) {
            gameOver = true;
            message += player.hp === 0 ? "\nDefeat! Your opponent won!" : "\nVictory! You won the battle!";
        } else {
            checkEmptyDecks();
        }
    }

    function playCard(index: number): void {
        if (gameOver || !player.hand[index] || player.chakra < player.hand[index].cost) return;
        if (newPlayerTurn) {
            message = "YOUR TURN";
            newPlayerTurn = false;
        }
        message += "\n" + useCard(player, enemy, index);
        checkDefeat();
        player = player;
        enemy = enemy;
    }

    // Encerra a partida se ambos os baralhos estiverem esgotados.
    function checkEmptyDecks(): void {
        if (player.hand.length === 0 && player.drawPile.length === 0 &&
            enemy.hand.length === 0 && enemy.drawPile.length === 0) {
            message += player.hp > enemy.hp ? "\nVictory by remaining HP!" :
                player.hp < enemy.hp ? "\nDefeat by remaining HP!" : "\nDraw!";
            gameOver = true;
        }
    }

    // Executa o turno completo do adversário, somente após PASS TURN.
    function enemyAttack(): void {
        enemy.chakra = Math.min(enemy.chakra, enemy.chakraLimit);
        enemy.chakraLimit = 3;
        while (!gameOver) {
            const playable: number[] = [];
            for (let i = 0; i < enemy.hand.length; i++) {
                if (enemy.hand[i].cost <= enemy.chakra) {
                    playable.push(i);
                }
            }

            if (playable.length === 0) {
                enemy.chakra = Math.min(3, enemy.chakra + 1);
                enemy.damageMultiplier = 1;
                enemy.curseDamage = 0;
                player.damageReduction = 0;
                player.chakra = Math.min(player.chakra, player.chakraLimit);
                player.chakraLimit = 3;
                message += "\nYOUR TURN";
                newPlayerTurn = true;
                break;
            }

            const index = playable[Math.floor(Math.random() * playable.length)];
            message += "\n" + useCard(enemy, player, index);
            checkDefeat();
        }
    }

    // Permite passar voluntariamente o turno durante a batalha.
    function passTurn(): void {
        if (gameOver) {
            return;
        }

        // Recupera chakra exclusivamente ao passar o turno.
        player.chakra = Math.min(3, player.chakra + 1);
        player.damageMultiplier = 1;
        player.curseDamage = 0;
        enemy.damageReduction = 0;
        message = "OPPONENT TURN — " + enemy.name;
        enemyAttack();
        player = player;
        enemy = enemy;

    }
</script>

<div class="fundo-menu battle-page">

    <div class="battle-layout">
    {#each [player, enemy] as fighter, side}
        <aside class="side-panel" class:player-side={side === 0} class:enemy-side={side === 1}>
            <h2>{fighter.name}</h2>
            <h3>LAST CARD USED</h3>
            {#if fighter.usedCards.length > 0}
                {@const card = fighter.usedCards[fighter.usedCards.length - 1]}
                <CardView {card} deck={fighter.name} compact={true} />
            {:else}
                <div class="side-card empty-card">No card used yet</div>
            {/if}
            <CardBack name={fighter.name} remaining={fighter.drawPile.length} />
            <button class="discard-button" aria-expanded={openDiscard === (side === 0 ? "player" : "enemy")} on:click={() => { const key = side === 0 ? "player" : "enemy"; openDiscard = openDiscard === key ? null : key; }}>
                USED CARDS <span>{fighter.usedCards.length}</span><small>View cards</small>
            </button>
            {#if openDiscard === (side === 0 ? "player" : "enemy")}
                <div class="discard-list">
                    {#each fighter.usedCards as card}
                        <div class:legendary-effect={card.legendary}>{card.name} — Cost: {card.cost}</div>
                    {:else}<p>No cards used yet.</p>{/each}
                </div>
            {/if}
        </aside>
    {/each}
    <div class="battle-container">

        <h1>LEGENDARY SANNIN</h1>

        <!-- Exibe as informações de vida e chakra dos participantes. -->
        <div class="battle-status">

            <div class="fighter">
                <Character name={player.name} />
                <h2>{player.name}</h2>

                <p>Player HP: {player.hp}/100</p>

                <div class="health-bar">
                    <div
                        class="health-fill player-health"
                        style="width: {player.hp}%"
                    ></div>
                </div>

                <p>Chakra: {player.chakra}/3</p>
                {#if player.damageMultiplier === 2}<p class="legendary-effect">Double damage active</p>{/if}
                {#if player.curseDamage}<p class="legendary-effect">Cursed: 30 HP per chakra spent</p>{/if}
                {#if player.damageReduction}<p class="legendary-effect">Protection: {player.damageReduction}%</p>{/if}
                {#if player.chakraLimit < 3}<p class="legendary-effect">Next turn chakra limited</p>{/if}
            </div>

            <div class="fighter">
                <Character name={enemy.name} />
                <h2>{enemy.name} (Opponent)</h2>

                <p>Enemy HP: {enemy.hp}/100</p>

                <div class="health-bar">
                    <div
                        class="health-fill enemy-health"
                        style="width: {enemy.hp}%"
                    ></div>
                </div>
                <p>Chakra: {enemy.chakra}/3</p>
                {#if enemy.damageMultiplier === 2}<p class="legendary-effect">Double damage active</p>{/if}
                {#if enemy.curseDamage}<p class="legendary-effect">Cursed: 30 HP per chakra spent</p>{/if}
                {#if enemy.damageReduction}<p class="legendary-effect">Protection: {enemy.damageReduction}%</p>{/if}
                {#if enemy.chakraLimit < 3}<p class="legendary-effect">Next turn chakra limited</p>{/if}
                <p>Cards in hand: {enemy.hand.length}</p>
                <p>Cards remaining in deck: {enemy.drawPile.length}</p>
            </div>

        </div>

        <h2>Your Cards</h2>

        <!-- Mostra quantas cartas ainda estão disponíveis para compra. -->
        <p>Cards remaining in deck: {player.drawPile.length}</p>

        <!-- Percorre as cartas da mão e apresenta seus atributos. -->
        <div class="card-list">
            {#each player.hand as card, index}
                <CardView {card} deck={player.name} multiplier={player.damageMultiplier}>
                    <button on:click={() => playCard(index)} disabled={gameOver || player.chakra < card.cost}>USE CARD</button>
                </CardView>
            {/each}
        </div>

        <!-- Permite passar voluntariamente o turno durante a batalha. -->
        {#if !gameOver}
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

</div>

<style>
    .legendary-effect { color: #f4d477; font-weight: bold; }
    .battle-layout { display: grid; grid-template-columns: minmax(150px, 220px) minmax(0, 800px) minmax(150px, 220px); grid-template-areas: "left center right"; gap: 20px; align-items: start; width: min(100%, 1280px); margin: 0 auto; padding: 16px; box-sizing: border-box; }
    .battle-layout > .battle-container { grid-area: center; width: 100%; min-width: 0; box-sizing: border-box; margin: 0; }
    .player-side { grid-area: left; } .enemy-side { grid-area: right; }
    .side-panel { display: flex; flex-direction: column; align-items: center; gap: 12px; color: #efd6ac; text-align: center; min-width: 0; }
    .side-panel h2, .side-panel h3 { margin: 0; color: #f0c479; overflow-wrap: anywhere; }
    .side-card, .discard-button, .discard-list { background: #382318; border: 1px solid #b88642; border-radius: 8px; padding: 14px; box-sizing: border-box; width: 100%; }
    .side-card { min-height: 210px; font-size: 13px; }
    .empty-card { display: grid; place-items: center; border-style: dashed; }
    .discard-button { display: flex; flex-direction: column; align-items: center; gap: 8px; color: #f0c479; max-width: 160px; }
    .discard-button span { font-size: 28px; font-weight: bold; }
    .discard-button { cursor: pointer; } .discard-list { max-height: 220px; overflow: auto; font-size: 13px; text-align: left; } .discard-list div { padding: 6px 0; border-bottom: 1px solid #805b39; }
    @media (max-width: 900px) { .battle-layout { grid-template-columns: minmax(0,1fr) minmax(0,1fr); grid-template-areas: "center center" "left right"; gap: 12px; } }

    /* Layout compacto: apenas apresentação, sem alterar as regras. */
    .battle-page { padding: 10px; align-items: flex-start; }
    .battle-layout { width: min(100%, 1500px); grid-template-columns: minmax(130px, 180px) minmax(0, 1fr) minmax(130px, 180px); gap: 12px; padding: 4px; }
    .battle-layout > .battle-container { max-width: none; padding: 14px; }
    .battle-container h1 { margin: 0 0 12px; font-size: clamp(20px, 2.2vw, 30px); }
    .battle-container h2 { margin: 8px 0; font-size: 18px; }
    .battle-container p { margin: 5px 0; }
    .battle-status { gap: 12px; margin: 0 0 10px; }
    .fighter { display: grid; grid-template-columns: minmax(75px, 30%) minmax(0, 1fr); gap: 4px 10px; align-content: center; align-items: center; padding: 10px; min-width: 0; font-size: 13px; }
    .fighter :global(.portrait) { grid-column: 1; grid-row: 1 / span 8; width: 100%; height: 132px; object-position: center 28%; }
    .fighter h2, .fighter p, .fighter .health-bar { grid-column: 2; margin: 0; }
    .fighter h2 { font-size: 16px; }
    .health-bar { height: 12px; }
    .card-list { grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin: 10px 0; }
    .battle-container button { padding: 8px 12px; }
    .battle-message p { white-space: pre-line; }
    .battle-message { margin: 10px 0; padding: 8px; max-height: 72px; overflow: auto; font-size: 13px; }
    .battle-container .menu { margin: 8px auto 0; padding: 8px 12px; font-size: 13px; }
    .side-panel { gap: 8px; position: relative; }
    .side-panel h2 { font-size: 18px; }
    .side-panel h3 { font-size: 14px; }
    .side-card { min-height: 145px; padding: 9px; font-size: 12px; }
    .side-panel :global(.deck) { max-width: 110px; }
    .discard-button { padding: 8px; gap: 3px; }
    .discard-button span { font-size: 22px; }
    .discard-list { position: absolute; top: 100%; z-index: 2; max-height: 160px; }
    @media (min-width: 901px) and (max-height: 720px) {
        .fighter :global(.portrait) { height: 105px; }
        .battle-layout > .battle-container { padding: 9px; }
        .battle-container h1 { margin-bottom: 6px; }
        .battle-message { max-height: 48px; }
        .side-panel :global(.deck) { max-width: 90px; }
    }
    @media (max-width: 900px) {
        .battle-layout { grid-template-columns: repeat(2, minmax(0, 1fr)); grid-template-areas: "center center" "left right"; }
        .discard-list { position: static; }
    }
    @media (max-width: 650px) {
        .battle-status, .card-list { grid-template-columns: repeat(2, minmax(0, 1fr)); }
        .fighter { display: flex; flex-direction: column; }
        .fighter :global(.portrait) { height: 100px; }
    }
</style>

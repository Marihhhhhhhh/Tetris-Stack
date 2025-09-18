# Tetris-Stack

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define MAX 5   // Capacidade máxima da fila

// ------------------- Estrutura da Peça -------------------
typedef struct {
    char nome;  // Tipo da peça: 'I', 'O', 'T', 'L'
    int id;     // Identificador único
} Peca;

// ------------------- Estrutura da Fila Circular -------------------
typedef struct {
    Peca pecas[MAX]; // Vetor que armazena as peças
    int frente;      // Índice do primeiro elemento
    int tras;        // Índice do último elemento
    int qtd;         // Quantidade de elementos na fila
} Fila;

// ------------------- Variável global para IDs -------------------
int contadorID = 0;

// ------------------- Funções de Fila -------------------
void inicializarFila(Fila* f) {
    f->frente = 0;
    f->tras = -1;
    f->qtd = 0;
}

int filaVazia(Fila* f) {
    return f->qtd == 0;
}

int filaCheia(Fila* f) {
    return f->qtd == MAX;
}

// Gera uma nova peça automaticamente
Peca gerarPeca() {
    Peca nova;
    char tipos[] = {'I', 'O', 'T', 'L'};
    nova.nome = tipos[rand() % 4];   // escolhe um tipo aleatório
    nova.id = contadorID++;          // ID único incremental
    return nova;
}

// Insere uma peça no final da fila
void enfileirar(Fila* f, Peca p) {
    if (filaCheia(f)) {
        printf("⚠️  A fila está cheia! Não é possível inserir nova peça.\n");
        return;
    }
    f->tras = (f->tras + 1) % MAX;
    f->pecas[f->tras] = p;
    f->qtd++;
}

// Remove uma peça da frente da fila
Peca desenfileirar(Fila* f) {
    Peca vazia = {'-', -1};
    if (filaVazia(f)) {
        printf("⚠️  A fila está vazia! Nenhuma peça para jogar.\n");
        return vazia;
    }
    Peca p = f->pecas[f->frente];
    f->frente = (f->frente + 1) % MAX;
    f->qtd--;
    return p;
}

// Mostra todas as peças da fila
void mostrarFila(Fila* f) {
    printf("\n🎮 Fila de peças: ");
    if (filaVazia(f)) {
        printf("[vazia]\n");
        return;
    }
    int idx = f->frente;
    for (int i = 0; i < f->qtd; i++) {
        printf("[%c %d] ", f->pecas[idx].nome, f->pecas[idx].id);
        idx = (idx + 1) % MAX;
    }
    printf("\n");
}

// ------------------- Função Principal -------------------
int main() {
    srand(time(NULL)); // Semente para gerar peças aleatórias

    Fila fila;
    inicializarFila(&fila);

    // Preenche fila inicial com 5 peças
    for (int i = 0; i < MAX; i++) {
        enfileirar(&fila, gerarPeca());
    }

    int opcao;
    do {
        mostrarFila(&fila);

        printf("\n--- Menu ---\n");
        printf("1 - Jogar peça (dequeue)\n");
        printf("2 - Inserir nova peça (enqueue)\n");
        printf("0 - Sair\n");
        printf("Opção: ");
        scanf("%d", &opcao);

        if (opcao == 1) {
            Peca jogada = desenfileirar(&fila);
            if (jogada.id != -1) {
                printf("👉 Você jogou a peça: [%c %d]\n", jogada.nome, jogada.id);
            }
        }
        else if (opcao == 2) {
            Peca nova = gerarPeca();
            enfileirar(&fila, nova);
            if (!filaCheia(&fila)) {
                printf("✅ Nova peça adicionada: [%c %d]\n", nova.nome, nova.id);
            }
        }
        else if (opcao == 0) {
            printf("👋 Encerrando o jogo...\n");
        }
        else {
            printf("⚠️  Opção inválida! Tente novamente.\n");
        }

    } while (opcao != 0);

    return 0;
}

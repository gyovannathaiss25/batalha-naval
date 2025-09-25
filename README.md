# batalha-naval
#include <stdio.h>

#define TAM_TABULEIRO 10   // Tamanho do tabuleiro
#define TAM_NAVIO 3        // Tamanho fixo dos navios

int main() {
    // 1. Criar e inicializar o tabuleiro com 0 (água)
    int tabuleiro[TAM_TABULEIRO][TAM_TABULEIRO] = {0};

    // 2. Coordenadas iniciais dos navios (definidas diretamente)
    int navioHorizontalLinha = 2;
    int navioHorizontalColuna = 3;

    int navioVerticalLinha = 5;
    int navioVerticalColuna = 7;

    // 3. Posicionar o navio horizontal
    for (int i = 0; i < TAM_NAVIO; i++) {
        tabuleiro[navioHorizontalLinha][navioHorizontalColuna + i] = 3;
    }

    // 4. Posicionar o navio vertical
    for (int i = 0; i < TAM_NAVIO; i++) {
        tabuleiro[navioVerticalLinha + i][navioVerticalColuna] = 3;
    }

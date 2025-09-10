#include <stdio.h>
#include "cartas.h"

void compararCartas(Carta c1, Carta c2, int atributo) {
    int v1, v2;
    switch (atributo) {
        case 1: v1 = c1.velocidade; v2 = c2.velocidade; break;
        case 2: v1 = c1.potencia;   v2 = c2.potencia;   break;
        case 3: v1 = c1.peso;       v2 = c2.peso;       break;
        default: 
            printf("Atributo inválido!\n");
            return;
    }

    if (v1 > v2)
        printf("%s venceu!\n", c1.nome);
    else if (v1 < v2)
        printf("%s venceu!\n", c2.nome);
    else
        printf("Empate!\n");
}

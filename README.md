# Criptografia-em-C
Projeto criado em sala de aula, Criptografia SHIFT + PA em código C funcionando perfeitamente 

#include <stdio.h>
#include <string.h>

int main() {

  char texto[100];
  int shift, chavePA, razao;

  printf("Digite uma palavra: ");
  scanf("%s", texto);

  printf("Digite o shift fixo da Cifra de Cesar (ex: 3): ");
  scanf("%d", &shift);

  printf("Digite a chave inicial da PA (ex: 2): ");
  scanf("%d", &chavePA);

  printf("Digite a razao da PA (ex: 1): ");
  scanf("%d", &razao);

  int i;
  char c;

  for (i = 0; texto[i] != '\0'; i++) {
    c = texto[i];

    if (c >= 'a' && c <= 'z') {
      c = ((c - 'a' + shift) % 26) + 'a';
    } 
    else if (c >= 'A' && c <= 'Z') {
      c = ((c - 'A' + shift) % 26) + 'A';
    }

    texto[i] = c;

  }

  for (i = 0; texto[i] != '\0'; i++) {
    
    c = texto[i];

    int desloc = chavePA + i * razao;

    if (c >= 'a' && c <= 'z') {
      c = ((c - 'a' + desloc) % 26) + 'a';
    } 
    else if (c >= 'A' && c <= 'Z') {
      c = ((c - 'A' + desloc) % 26) + 'A';
    }

    texto[i] = c;
  }

  printf("\nTexto duplamente criptografado: %s\n", texto);
  
  return 0;
}

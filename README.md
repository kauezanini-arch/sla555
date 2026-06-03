#include <stdio.h>

float calcular_media(float nota1, float nota2, float nota3)
{
    float media = (nota1 + nota2 + nota3)/3;
    return media;
}

int main() {
    float nota1, nota2, nota3, media;
    
   
    n1 = 8.5; 
    n2 = 7.0; 
    n3 = 9.5; 
    m = calcular_media(n1, n2, n3) 
    
    if (m >= 7.0) {
        printf("Media: %.2f - aprovado\n", m); 
    } else if (m >= 5.0) {
        printf("Media: %.2f - recuperacao\n", m); 
    } else {
        printf("Media: %.2f - reprovado\n", m);
    }
    
    n1 = 6.5;
    n2 = 4.0;
    n3 = 8.0;
    m = (n1 + n2 + n3) / 3; 
    
    if (m >= 7.0) {
        printf("Media: %.2f - aprovado\n", m); 
    } else if (m >= 5.0) {
        printf("Media: %.2f - recuperacao\n", m); 
    } else {
        printf("Media: %.2f - reprovado\n", m); 
    }
    
    return 0; 
}

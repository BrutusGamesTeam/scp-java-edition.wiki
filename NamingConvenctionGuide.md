# Guia de Convenções de Nomenclatura
Por razões próprias, algumas classes tem nomes de campos que saem do padrão do Java

***

Algumas delas são na maioria das vezes **_classes que permitem instâncias e precisam de evitar conflitos com nomes existentes_**

***

Exemplo de nomes:
1. [Identificador da sua anomalia S.C.P] **Underscore separando** [Nome do campo ou função da classe]: onde o **_Identificador da anomalia S.C.P_** e **_Nome do campo ou função_** deve seguir o clássico estilo **_camelCase_** enquanto separados por um **Underscore** (como exemplo genérico: ```void scp173_snapNeck(target)``` que retorna nada por ser do **_Tipo void_** mas o argumento do alvo representa uma entidade qualquer cujo seja uma **_Instância da classe Entity.java_**).

Opcional: usar comentários usando uma variante de **_Title Case_** com as palavras-chave destacada como:

1. > // Execute a Função da Anomalia S.C.P
2. > // Mate o Alvo em um Raio de tantos Metros
3. > // Faz a Entidade Falar com Sincronização Labial
4. > // Obtenha a Entidade mais Próxima da Anomalia S.C.P
5. > // Faz com que a Anomalia S.C.P Siga o Alvo Definido pelo Argumento da Entidade
6. > // Aplique uma certa Quantidade de Dano para a Anomalia S.C.P
7. > // Permite a Entidade fazer uma Dança "Gangman-Style" ao ver o Jogador

Antes era somente as palavras-chave para destacar, mas a partir de hoje inclui a primeira palavra juntamente.

## Por que não usar ```scp173SnapNeck``` sem o uso de **Underscore**?
Por razões que combinam estética com facilidade de localizar.

## Necessário saber que
Todos os seus CPacks devem ter os seus scripts no pacote ```org.scp.custom```.
Não deve em hipótese alguma ficar em uma pasta anterior ou posterior

## Exemplos de scripts customizados seguindo as convenções listadas (apenas)
```java
// Pacote do Código
package org.scp.custom;

// Importações Importantes
import org.scp.api.java.Entity;

// Classe que Representa uma Entidade Customizada (Baby do Resident Evil 8 como Exemplo)
public class Baby extends Entity
{
    // Construtores Básicos
    
    // Construtor Único
    public Baby()
    {
        // Chame o Construtor da Classe Herdada com o Nome
        super("Me after touch on radioative trash and get rabies");
    }
    
    // Funções
    
    @Override
    // Persegue um novo Alvo
    public void baby_chaseTarget(Entity newTarget)
    {
        // Imprime um Texto da Perseguição
        System.out.println("[Entidade] > O alvo " + newTarget.entity_getPrintName() + " está sendo perseguido por " + this.entity_getPrintName());
    }
}
```

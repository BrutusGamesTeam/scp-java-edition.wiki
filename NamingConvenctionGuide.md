# Guia de Convenções de Nomenclatura
Por razões próprias, algumas classes tem nomes de campos que saem do padrão do Java

***

Algumas delas são na maioria das vezes **_classes que permitem instâncias e precisam de evitar conflitos com nomes existentes_**

***

Exemplo de nomes:
1. <Identificador da sua anomalia S.C.P>_<Nome do campo ou função da classe>: onde o **_Identificador da anomalia S.C.P_** e **_Nome do campo ou função_** deve seguir o clássico estilo **_camelCase_** enquanto separados por um **Underscore** (como exemplo genérico: scp173_snapNeck(target) que retorna nada por ser do **_Tipo void_** e o argumento do alvo representa uma entidade qualquer cujo seja uma **_Instância da classe Entity.java_** )

Opcional: usar comentários usando uma variante de **_Title Case_** com leves diferenças, como:

1. > // Execute tal Função da Anomalia S.C.P
2. > // Mate tal Alvo num Raio de tantos Metros
3. > // faz tal Entidade Falar com Sincronização Labial
4. > // Obtenha a Entidade mais Próxima da Anomalia S.C.P
5. > // faz com que a Anomalia S.C.P Siga o Alvo Definido pelo Argumento da Entidade
6. > // Aplique uma certa Quantidade de Dano para a Anomalia S.C.P
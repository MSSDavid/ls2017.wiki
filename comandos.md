# Aula 3

## A.
    cat -n <arquivo>
## B. 
    for a in 'find . -name "*.java"'; do wc -l $a; done | sort -r
## C. 
    ls *Test.txt | wc -l
## D. 
    grep "main" *.java

# AS 3

## I.
Muitos programas lêem entrada do usuário uma linha de cada vez.  A biblioteca history é capaz de manter o controle dessas linhas, associar dados arbitrários a cada linha e utilizar informações de linhas anteriores na composição de novos comandos.
## II.
    man
## III.
rsync é um programa para transferência de arquivos e atualização remota. 
## IV. 
    tail -f <arquivo>



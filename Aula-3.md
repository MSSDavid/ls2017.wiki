#Aula 3

##A.
    cat -n <arquivo>
##B. 
    for a in 'find . -name "*.java"'; do wc -l $a; done | sort -r
##C. 
    ls *Test.txt | wc -l
##4. 
    tail -f <arquivo>
##5.
    grep "main" *.java
    



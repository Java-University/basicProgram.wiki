* Java program to calculate and print Fibonacci number using both recursion 
* and Iteration. 
* Fibonacci number is sum of previous two Fibonacci numbers fn= fn-1+ fn-2 
* first 10 Fibonacci numbers are 1, 1, 2, 3, 5, 8, 13, 21, 34, 55 


****** Print Fibonacci Using Recursive******

SOP("0"+  +"1");
printFabonacci(5);

void printFabonacci(int count) {
 static int n1=0,n2=1,n3=0;    

if(count>0) {
n3=n1+n2;
System.out.print(" "+n3);   
n1=n2;
n2=n3;
printFibonacci(count-1);    // as first two already get printed 
  }
}

O/P ==>  0 1 1 2 3 



****** Print Fibonacci Using Non-Recursive******
SOP("0"+  +"1");
printFabonacci(5));

void printFabonacci(int count) {
int n1=0, n2 = 1;
int n3=0;  

do{
n3=n1+n2;
SOP(n3);
n1=n2;
n2=n3;
count --;
 } while(count>0) ) 

}

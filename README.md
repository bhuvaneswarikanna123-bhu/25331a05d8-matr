# 25331a05d8-matr
#include <stdio.h>
int main(){
int a[10][10],i,j,rows,cols;
printf("25331a05d8\n");
printf("enter rows and cols:");
scanf("%d%d",&rows,&cols);
printf("enter matrix elements:");
for(i=0;i<rows;i++){
for(j=0;j<cols;j++){
scanf("%d",&a[i][j]);
}
}
printf("matrix is:\n");
for(i=0;i<rows;i++){
for(j=0;j<cols;j++){
printf("%d",a[i][j]);
}
printf("\n");
}
return 0;
}

# second-largest-element-in-an-array
#include<stdio.h>
int main(){
	int a[10]={9,11,44,14,17,15,18,19,13,10};
	int max=-10000,second=-10000;
	for(int i=0;i<10;i++){
		if(a[i]>max){
			second=max;
			max=a[i];
		}
		else if(a[i]>second && a[i]!=0){
			second=a[i];
		}
	}
	printf("%d",second);
	return 0;
}

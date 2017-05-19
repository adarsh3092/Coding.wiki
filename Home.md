/* package codechef; // don't place package name! */

import java.util.*;
import java.lang.*;
import java.io.*;

/* Name of the class has to be "Main" only if the class is public. */
class Codechef
{
    static void NumberSeraching(int a[],int v){
        int l=0,h=a.length-1,index=-1;
        
        while(l<=h){
            int mid=l+(h-l)/2;
            if(a[mid]==v){
                index=mid;
                break;
                
            }
            else if(a[mid]<v){
                l=mid+1;
            }
            else{
                h=mid-1;
            }
            
        }
        System.out.println(index);
    }
	public static void main (String[] args) throws java.lang.Exception
	{   Scanner sc = new Scanner(System.in);
	
	        int v=sc.nextInt();
	        int n=sc.nextInt();
	        int a[]= new int[n];
	        for(int i=0;i<a.length;i++){
	            a[i]=sc.nextInt();
	        }
	    NumberSeraching(a,v);
	}
}


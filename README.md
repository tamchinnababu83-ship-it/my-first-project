
package CHINNAHAC;
import java.util.*;
public class Sumofdigit8 {
    public static void main (String[] args){
        Scanner sc = new Scanner (System.in);
        int d,n = sc.nextInt();
        int sum=0;
        while(n!=0){
            d=n%10;
            sum=sum+d;
            n=n/10;
        }
        System.out.print(sum);
    }
}

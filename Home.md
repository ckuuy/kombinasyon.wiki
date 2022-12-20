import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        int n, r, i, kombinasyon;
        int rr = 1, nn = 1;
        Scanner input = new Scanner(System.in);

        System.out.print("Enter the n number: ");
        n = input.nextInt();

        System.out.print("Enter the r number: ");
        r = input.nextInt();

        for (i = 1; i <= r; i++) {
            rr *= i;
            nn *= n;
            n--;
        }
        kombinasyon = nn / rr;
        System.out.print("Answer :" + kombinasyon);
    }
}
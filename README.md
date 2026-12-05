# Guessergame-challenge
/******************************************************************************

                            Online Java Compiler.
                Code, Compile, Run and Debug java program online.
Write your code in this editor and press "Run" button to execute it.

*******************************************************************************/
import java.util.*;
public class Main
{
    public static void guessingnumberGame(){
        Scanner sc = new Scanner(System.in);
        
        int number = 1+(int)(100*Math.random()); //random number generation method
        
        int k = 5; //5 attemts
        
        System.out.print("A number is choosen between the range of 1 to 100");
        
        System.out.println("You have " + k + "number of attempts for choosing the number.");
        
        for (int i = 0; i < k; i++){
            
            System.out.println("Enter your guess:");
            int guess = sc.nextInt();
            
            if(guess == number){
                System.out.println("Congratulations, You guessed the correct number!");
            }else if(guess < number){
                System.out.println("The number is greater than the " + guess);
            }else{
                System.out.println("The number is lessser than the " + guess);
            }
        }
        
        System.out.println("You have exhausted the all attempts. The correct number was " + number);
        sc.close();
    }
    
	public static void main(String[] args) { 
		guessingnumberGame();
	}
}

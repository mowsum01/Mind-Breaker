using System;

class Program
{
    static int playerHP = 100;
    static int enemyHP = 100;
    static int energy = 0;
    static int round = 1;

    static Random random = new Random();

    static void Main()
    {
        Console.Title = "MIND BREAKER";

        Console.WriteLine("================================");
        Console.WriteLine("       MIND BREAKER");
        Console.WriteLine("      THE ULTIMATE DUEL");
        Console.WriteLine("================================");

        while (playerHP > 0 && enemyHP > 0)
        {
            Console.WriteLine($"\n========== ROUND {round} ==========");
            ShowStatus();

            Console.WriteLine("\n1. Light Attack");
            Console.WriteLine("2. Heavy Attack (30 Energy)");
            Console.WriteLine("3. Block");
            Console.WriteLine("4. Dodge");
            Console.WriteLine("5. Special Attack (100 Energy)");

            Console.Write("\nChoose your move: ");


            if (!int.TryParse(Console.ReadLine(), out int choice))
            {
                Console.WriteLine("\nInvalid choice! Type a number from 1 to 5.");
                continue;
            }

            bool blocking = false;
            bool dodging = false;

            switch (choice)
            {
                case 1:
                    int lightDamage = random.Next(10, 19);
                    enemyHP = Math.Max(0, enemyHP - lightDamage);
                    energy = Math.Min(100, energy + 15);

                    Console.WriteLine($"\nYou dealt {lightDamage} damage!");
                    break;

                case 2:
                    if (energy >= 30)
                    {
                        energy -= 30;

                        int heavyDamage = random.Next(24, 36);
                        enemyHP = Math.Max(0, enemyHP - heavyDamage);

                        Console.WriteLine($"\nHeavy Attack! {heavyDamage} damage!");
                    }
                    else
                    {
                        Console.WriteLine("\nNot enough energy!");
                        continue;
                    }
                    break;

                case 3:
                    blocking = true;
                    energy = Math.Min(100, energy + 20);

                    Console.WriteLine("\nYou are blocking!");
                    break;

                case 4:
                    dodging = true;
                    energy = Math.Min(100, energy + 10);

                    Console.WriteLine("\nYou are preparing to dodge!");
                    break;

                case 5:
                    if (energy >= 100)
                    {
                        energy = 0;

                        int specialDamage = random.Next(40, 56);
                        enemyHP = Math.Max(0, enemyHP - specialDamage);

                        Console.WriteLine($"\nSPECIAL ATTACK! {specialDamage} damage!");
                    }
                    else
                    {
                        Console.WriteLine("\nNot enough energy!");
                        continue;
                    }
                    break;

                default:
                    Console.WriteLine("\nInvalid choice! Try again.");
                    continue;
            }

            if (enemyHP <= 0)
                break;

            Console.WriteLine("\nEnemy is attacking...");

            int enemyDamage = random.Next(10, 22);

            bool enemyHeavy = random.Next(0, 100) < 35;

            if (enemyHeavy)
            {
                enemyDamage += 7;
                Console.WriteLine("Enemy used Heavy Attack!");
            }
            else
            {
                Console.WriteLine("Enemy used Light Attack!");
            }

            if (blocking)
            {
                enemyDamage /= 4;
                Console.WriteLine("Your block reduced the damage!");
            }

            if (dodging)
            {
               
                bool success = random.Next(0, 100) < 50;

                if (success)
                {
                    enemyDamage = 0;
                    Console.WriteLine("Perfect Dodge!");
                }
                else
                {
                    enemyDamage /= 2;
                    Console.WriteLine("Dodge failed!");
                }
            }

            playerHP = Math.Max(0, playerHP - enemyDamage);

            Console.WriteLine($"You lost {enemyDamage} HP!");

            round++;
        }

        Console.WriteLine("\n================================");

      
        ShowStatus();
        Console.WriteLine("--------------------------------");

        if (playerHP > 0)
        {
            Console.WriteLine("       YOU WIN!");
            Console.WriteLine("    DEMON DEFEATED!");
        }
        else
        {
            Console.WriteLine("       GAME OVER!");
            Console.WriteLine("       YOU LOST!");
        }

        Console.WriteLine("================================");

        Console.WriteLine("\nPress any key to exit...");

        
        try { Console.ReadKey(); }
        catch (InvalidOperationException) { Console.ReadLine(); }
    }

    static void ShowStatus()
    {
        Console.WriteLine($"Player HP : {playerHP}/100");
        Console.WriteLine($"Enemy HP  : {enemyHP}/100");
        Console.WriteLine($"Energy    : {energy}/100");
    }
}

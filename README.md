using System;

class Program
{
    static void Main()
    {
        int width = 30;
        int height = 12;

        int playerX = width / 2;
        int playerY = height / 2;

        Random random = new Random();

        int starX = random.Next(1, width - 1);
        int starY = random.Next(0, height);

        int score = 0;
        bool playing = true;

        Console.WriteLine("C# MINI GAME");
        Console.WriteLine("Use W A S D to move");
        Console.WriteLine("Collect *");
        Console.WriteLine("Press Q to quit");

        while (playing)
        {
            Console.WriteLine();
            Console.WriteLine("Score: " + score);
            Console.WriteLine(new string('#', width));

            
            for (int y = 0; y < height; y++)
            {
                Console.Write("#");

                for (int x = 1; x < width - 1; x++)
                {
                    if (x == playerX && y == playerY)
                    {
                        Console.Write("@");
                    }
                    else if (x == starX && y == starY)
                    {
                        Console.Write("*");
                    }
                    else
                    {
                        Console.Write(" ");
                    }
                }

                Console.WriteLine("#");
            }

            Console.WriteLine(new string('#', width));
            Console.Write("Move (W/A/S/D) or Q to quit: ");

            
            string input = Console.ReadLine();

            if (string.IsNullOrEmpty(input))
            {
                continue;
            }

            char key = char.ToUpper(input[0]);

            if (key == 'Q')
            {
                playing = false;
            }
            else if (key == 'W' && playerY > 0)
            {
                playerY--;
            }
            else if (key == 'S' && playerY < height - 1)
            {
                playerY++;
            }
            else if (key == 'A' && playerX > 1)
            {
                playerX--;
            }
            else if (key == 'D' && playerX < width - 2)
            {
                playerX++;
            }

            
            if (playerX == starX && playerY == starY)
            {
                score++;

                do
                {
                    starX = random.Next(1, width - 1);
                    starY = random.Next(0, height);
                }
                while (starX == playerX && starY == playerY);

                Console.WriteLine("You collected the star!");
            }
        }

        Console.WriteLine();
        Console.WriteLine("GAME OVER!");
        Console.WriteLine("Final Score: " + score);
    }
}

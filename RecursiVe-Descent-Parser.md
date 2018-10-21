static Char Set = '\0';
        static string input = "";
        static int counter = 0;
        static void Main(string[] args)
        {
            while (true)
            {
                counter = 0;
                input = Console.ReadLine();
                Set = input[counter++];
                R();
            }
        }
        static void R()
        {
            if (Set == 'a')
            {
                T(true);
                if (Set == 'b')
                    Console.WriteLine("stop");
                else
                    Console.WriteLine("Error");
            }
            else if (Set == 'b')
            {
                T(false);
                if (Set == 'a')
                    Console.WriteLine("Stop");
                else
                    Console.WriteLine("Error");
            }
            else
                Console.WriteLine("Error");
        }
        static void T(bool startsWithA)
        {
            if (counter == input.Length)
                return;
            if (Set == 'a')
            {
                Match('a');
                T(true);
            }
            else if (Set == 'b')
            {
                Match('b');
                T(false);
            }
            else
            {
                Console.WriteLine("Error");
                return;
            }
        }
        private static void Match(char v)
        {
            if (Set == v)
                try
                {
                    Set = input[counter++];
                }
                catch (Exception)
                {
                    Set = input[input.Length - 1];
                }
        }

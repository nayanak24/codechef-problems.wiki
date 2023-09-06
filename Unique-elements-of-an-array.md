Welcome to the codechef-problems wiki!


python problems


Unique elements of an array 





fun main(args : Array<String>) {

    var t = readLine()!!.toInt()

    repeat(t){

        var N = readLine()!!.toInt()

        var A = readLine()!!.split(" ").map(String::toInt).toIntArray()

        var k = 0

        var container = IntArray(N)

        
        for(j in 0 until N)

        {

            var flag = true

            for(l in 0 until k)

            {
                if(container[l] == A[j])

                {
                    flag = false

                    break

                }

            }

            // add each unique element to array a new array 'container'

            if(flag)

            {

                container[k] = A[j]

                k++

            }

        }

        
        
        var unique = IntArray(k)

        var freq = IntArray(k)


        for(j in 0 until k)

        {

            unique[j] = container[j]

        }


        //Sort Array

        unique.sort()


        for(j in 0 until k)

        {

            for(l in 0 until N)

            {

                if(unique[j] == A[l])

                {

                    freq[j] += 1

                }

            }

        }


        for(j in 0 until k)

        {

            print("${unique[j]} ")

        }

        println()


        for(j in 0 until k)

        {

            print("${freq[j]} ")

        }

        println()

    }

}

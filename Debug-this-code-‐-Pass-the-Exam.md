//Debug the following code


import kotlin.math.min


fun main(args : Array<String>) {


    var t = readLine()!!.toInt()

    repeat(t){

        var(A,B,C) = readLine()!!.split(" ").map(String::toInt)


        var total_score = A + B + C;

        var minimum_score = min(A,min(B,C))

        if (total_score>=100 && minimum_score>=10)  

        {

            println("PASS")

        }

        else

        {
            println("FAIL")

        }

    }

}


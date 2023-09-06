
fun main(args : Array<String>) {


    var t = readLine()!!.toInt()

    repeat(t){

        var n = readLine()!!.toInt()

        if( n % 3 == 0)

        {

            println("Divisible by 3")

        }

        else

        {

            println("Not divisible by 3")

        }

        if( n % 2 == 0)

        {

            println("Even")

        }

        else

        {

            println("Odd")

        }

    }

}

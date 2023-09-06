

fun main(args : Array<String>) {

    var t = readLine()!!.toInt()


    repeat(t){

        var(X,Y) = readLine()!!.split(" ").map(String::toInt)

        if ((X == Y)  && (X>0 || Y>0))

        {

            println("YES")

        }

        else

        {

            println("NO")

        }

    }
}
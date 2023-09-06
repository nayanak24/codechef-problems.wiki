
fun main(args : Array<String>) {

    var t = readLine()!!.toInt()

    repeat(t){

        var(x,y,a) = readLine()!!.split(" ").map(String::toInt)

        //Complete the code......

        if (a>=x && a<y)

        {

            println("YES")

        }

         else

         {

             println("NO")

         }

    }

}

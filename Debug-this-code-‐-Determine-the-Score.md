
fun main(args : Array<String>) {

    var t = readLine()!!.toInt()

    repeat(t){

        var(x,n) = readLine()!!.split(" ").map(String::toInt)

        var points_per_testcase = x / 10

        var score = points_per_testcase * n

        println("$score")

    }

}

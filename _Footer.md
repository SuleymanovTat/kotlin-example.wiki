import kotlinx.serialization.Serializable<br>
import kotlinx.serialization.json.Json<br>
import kotlinx.serialization.list<br>
import com.suleymanovtat.planapplication.Example as Example1<br>


fun calc() = 2<br>

fun main() {<br>
    //todo вызывать методы в whan<br>
    when (calc()) {<br>
        1 -> println("1")<br>
        2 -> println("2")<br>
        3 -> println("3")<br>
        else -> println("error")<br>
    }<br>
    println(Json.stringify(User.serializer(), user1))<br>
    val jsonList = Json.stringify(User.serializer().list, users)<br>
    println(jsonList)<br>

    val user = Json.parse(User.serializer(), userStr)<br>
    println(user)<br>

    val list: List<User> = Json.parse(User.serializer().list, usersStr)<br>
    println(list)<br>
}

//todo experimental<br>
@Experimental(level = Experimental.Level.WARNING)<br>
annotation class Example {<br>
<br>
}<br>


@Serializable
data class User(val id: Int,
                val name: String,
                val lastName: String = "Suley",
                var work: String? = null

)<br>

val user1 = User(1, "ilmir1")<br>
val user2 = User(2, "ilmir2")<br>
val user3 = User(3, "ilmir3", "Nuri")<br>
val userStr = "{\"id\":1,\"name\":\"ilmir1\",\"lastName\":\"Suley\"}"<br>
val usersStr = "[{\"id\":1,\"name\":\"ilmir1\",\"lastName\":\"Suley\"},<br>{\"id\":2,\"name\":\"ilmir2\",\"lastName\":\"Suley\"},{\"id\":3,\"name\":\"ilmir3\",\"lastName\":\"Nuri\"}]"<br>

var users = listOf<User>(user1, user2, user3)<br>
`
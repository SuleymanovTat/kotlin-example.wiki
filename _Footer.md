`import kotlinx.serialization.Serializable`
`import kotlinx.serialization.json.Json`
`import kotlinx.serialization.list`
`import com.suleymanovtat.planapplication.Example as Example1`


`fun calc() = 2`

`fun main() {`
    `//todo вызывать методы в whan`
    `when (calc()) {`
        `1 -> println("1")`
        `2 -> println("2")`
        `3 -> println("3")`
        `else -> println("error")`
    `}`
    `println(Json.stringify(User.serializer(), user1))`
    `val jsonList = Json.stringify(User.serializer().list, users)`
    `println(jsonList)`

    `val user = Json.parse(User.serializer(), userStr)`
    `println(user)`

    `val list: List<User> = Json.parse(User.serializer().list, usersStr)`
    `println(list)`
`}`

`//todo experimental`
`@Experimental(level = Experimental.Level.WARNING)`
`annotation class Example {`

`}`


`@Serializable`
`data class User(val id: Int,`
                `val name: String,`
                `val lastName: String = "Suley",`
                `var work: String? = null`

`)`

`val user1 = User(1, "ilmir1")`
`val user2 = User(2, "ilmir2")`
`val user3 = User(3, "ilmir3", "Nuri")`
`val userStr = "{\"id\":1,\"name\":\"ilmir1\",\"lastName\":\"Suley\"}"`
`val usersStr = "[{\"id\":1,\"name\":\"ilmir1\",\"lastName\":\"Suley\"},{\"id\":2,\"name\":\"ilmir2\",\"lastName\":\"Suley\"},{\"id\":3,\"name\":\"ilmir3\",\"lastName\":\"Nuri\"}]"`

`var users = listOf<User>(user1, user2, user3)`

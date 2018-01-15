```Kotlin
data class MethodsInfo(val modifier: String, val returnName: String, val name: String, val parameters: String) {
    override fun toString(): String {
        return "$modifier $returnName $name($parameters)"
    }
}

fun parser(methods: Array<Method>): List<MethodsInfo> {
    val list = arrayListOf<MethodsInfo>()

    for (method in methods) {
        val parameters = method.parameters
        val pairs = parameters.map { "${Modifier.toString(method.modifiers)} ${it.type.simpleName} ${it.name}" }
        val join = TextUtils.join(", ", pairs)
        val info = MethodsInfo(Modifier.toString(method.modifiers), method.returnType.simpleName, method.name, join)
        list.add(info)
    }
    return list
}

fun Context.writeMethods(methods: Array<Method>) {
    val list = parser(methods)
    val folder = this.getExternalFilesDir(null)
    val file = File(folder, "RichUtils.txt")
    val builder = StringBuilder()

    list.sortedBy { it.name }

    (0 until list.size)
            .map { list[it] }
            .forEach {
                builder.append(it.toString())
                        .append("\n")
            }

    file.writeText(builder.toString())
}
```
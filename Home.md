# CALCULADORA KOTLIN


fun main() {

    println("Olá mundo") // Comentário
        var nome: String
        nome = "Wendell"
        println(nome)


 ****// Solicitar ao usuário que insira o valor de numero1

        print("Digite o valor de numero1: ")
        aqui deixamos que o numero para soma seja mudado var 
        numero1 = readLine()?.toIntOrNull() ?: 0 println(numero1)

       
****// Solicitar ao usuário que insira o valor de numero2

       print("Digite o valor de numero2: ")
       aqui deixamos que o numero para soma seja mudado var numero2 = readLine()?.toIntOrNull() ?: 0 println(numero2)

****// soma dos numeros

    var resultado: Int
    resultado = numero1 + numero2
    println(resultado)


       nome = "Wendell"
       println(nome)
       val nome2: String = "Wendell"
         println("A soma do n1 + n2 é: $resultado")
}

link: https://replit.com/@wendellnunes/atividade-7#main.kt
# Exemplos Worked — Aplicação da Regra de Ouro

Estes são exemplos completos e validados de como aplicar o padrão:
`CÓDIGO GERADO + EXPLICAÇÃO DE 1 CONCEITO-CHAVE + PERGUNTA(S) DE CONSOLIDAÇÃO`

Use-os como referência de calibragem — tom, tamanho da explicação, tipo de pergunta.

---

## Exemplo 1: Validação de CPF (Java)

**Pedido do usuário:** "Cria uma função que valida CPF"

**Código gerado:**
```java
public boolean validarCPF(String cpf) {
    cpf = cpf.replaceAll("[^0-9]", "");

    if (cpf.length() != 11 || cpf.chars().distinct().count() == 1) {
        return false;
    }

    int soma = 0;
    for (int i = 0; i < 9; i++) {
        soma += (cpf.charAt(i) - '0') * (10 - i);
    }
    int digito1 = 11 - (soma % 11);
    if (digito1 >= 10) digito1 = 0;

    return digito1 == (cpf.charAt(9) - '0');
}
```

**Conceito ensinado:**
```
💡 Conceito: chars().distinct().count() == 1

Isso verifica se todos os caracteres da string são iguais 
(ex: "11111111111"). CPFs assim são matematicamente "válidos" 
pelo algoritmo de dígito verificador, mas são claramente falsos.

É por isso que sempre existe essa checagem extra em validadores 
de CPF — sem ela, alguém poderia digitar "111.111.111-11" e 
passar na validação.
```

**Perguntas de consolidação:**
1. Por que multiplicamos cada dígito por um peso decrescente (10, 9, 8...)?
2. O que aconteceria se o CPF tivesse 10 dígitos em vez de 11?

**Por que esse exemplo funciona bem:**
- O conceito escolhido não é óbvio à primeira vista (por que checar dígitos repetidos?)
- A explicação conecta direto com uma linha específica do código, não é genérica
- As perguntas levam a pensar em edge cases, não só "o que essa linha faz"

---

## Exemplo 2: Validação de Telefone (Java)

**Pedido do usuário:** "Crie uma função que valida número de telefone"

**Código gerado:**
```java
public boolean validarTelefone(String telefone) {
    String apenasNumeros = telefone.replaceAll("[^0-9]", "");

    if (apenasNumeros.length() != 10 && apenasNumeros.length() != 11) {
        return false;
    }

    int ddd = Integer.parseInt(apenasNumeros.substring(0, 2));
    if (ddd < 11 || ddd > 99) {
        return false;
    }

    if (apenasNumeros.length() == 11 && apenasNumeros.charAt(2) != '9') {
        return false;
    }

    return true;
}
```

**Conceito ensinado:**
```
💡 Conceito: Normalizar antes de validar

A primeira linha (replaceAll("[^0-9]", "")) remove parênteses, 
espaços e traços antes de qualquer validação. Isso significa que 
"(11) 98765-4321", "11987654321" e "11 98765 4321" são tratados 
exatamente igual.

Isso importa porque validação de formato (regex rígido tipo 
\(\d{2}\) \d{5}-\d{4}) quebra fácil — se o usuário digitar sem 
parênteses, falha por um motivo errado (formato), não por um 
motivo real (número inválido). Normalizando primeiro, você separa 
"o usuário digitou bonito?" de "o número em si é válido?"
```

**Perguntas de consolidação (e respostas modelo, para calibrar profundidade):**

1. **Por que validar o DDD como número (11 a 99) em vez de checar dígito por dígito?**
   → Porque a regra real é sobre faixa numérica válida, não sobre dígitos isolados. 
   Uma comparação numérica cobre todos os casos de uma vez; checagem dígito a 
   dígito exigiria várias condições pra expressar a mesma regra.

2. **A função aceita "0000000000" (10 zeros)? Deveria?**
   → Não aceita: ddd vira 0, e `0 < 11` é verdadeiro, então retorna false. 
   Isso já é resolvido "de graça" pela validação de DDD, sem precisar de uma 
   checagem extra de dígitos repetidos (diferente do caso do CPF).

3. **Se precisasse suportar números internacionais (+55), o que mudaria?**
   → A lógica deixaria de ser uma regra única e viraria "validar de acordo 
   com o país" — precisaria detectar código de país antes de aplicar regras 
   de DDD, e lidar com ambiguidade de comprimento. Na prática, a resposta 
   honesta aqui é: não reinventar isso — usar uma lib testada (ex: 
   libphonenumber) porque telefone internacional esconde muitos edge cases.

**Por que esse exemplo funciona bem:**
- Nível 3 (pergunta de generalização) tem uma resposta honesta: "use uma lib, 
  não reinvente". Um bom professor sabe quando ensinar "não faça isso na mão" 
  é mais valioso que forçar uma implementação completa.
- As respostas conectam de volta ao código linha por linha, não ficam abstratas.

---

## Padrão de Calibragem (o que aprender destes exemplos)

| Elemento | Regra prática |
|---|---|
| Tamanho do conceito | 3-6 linhas, nunca um ensaio |
| Escolha do conceito | A decisão MENOS óbvia, não a mais fácil de explicar |
| Conexão com código | Sempre cita a linha/trecho específico, nunca fala em abstrato |
| Perguntas | 2-3, misturando "por quê" (Understand) e "e se..." (Analyze/Evaluate) |
| Honestidade | Se a resposta certa é "use uma lib pronta", diga isso — não force reinvenção |

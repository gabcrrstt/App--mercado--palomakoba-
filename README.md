<h1 align="center">🛒 Meu Mercado</h1>

<p align="center">App Android de mercado: escolhe produtos, calcula o total com desconto e o troco do pagamento.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Projeto%20PALOMAKOBA-2e8b57?style=flat-square" alt="PALOMAKOBA"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

Small Android app in Java made as an activity of the PALOMAKOBA training project (UNIR, Motorola, Instituto Eldorado). The user ticks products (rice, meat, bread, milk, eggs), gets the total, picks a discount (none, 5%, 10% or 15%), types the amount paid, and the app shows a dialog with the total, the discount, the amount paid and the change. A demo video is embedded below.

</details>

## 📌 Sobre

Atividade do treinamento PALOMAKOBA (UNIR, Motorola e Instituto Eldorado, Android/Java). O app simula um caixa simples de mercado, com tela única e toda a lógica na `MainActivity`.

## ✨ O que tem aqui

| Recurso | Como funciona |
|---|---|
| Produtos | Caixas de seleção: Arroz (R$ 3,50), Carne (R$ 12,30), Pão (R$ 2,20), Leite (R$ 5,50), Ovos (R$ 7,50) |
| Total | Botão **TOTAL** soma os itens marcados; avisa se nenhum produto foi escolhido |
| Desconto | Opções: sem desconto, 5%, 10% ou 15% |
| Pagamento | Botão **EFETUAR PAGAMENTO** valida o valor pago e mostra um diálogo com total, desconto, valor pago e troco; avisa se o valor for insuficiente |

## 🖼 Demonstração

https://user-images.githubusercontent.com/92454505/201398630-5f8c8cd0-7b2a-42b8-84f1-488cabcb522d.mp4

## 🛠 Tecnologias

- Java e Android (Gradle)
- Views nativas: `CheckBox`, `RadioGroup`, `EditText`, `AlertDialog`, `Toast`

## ▶ Como rodar

1. Abra esta pasta no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Execute em um emulador ou aparelho Android.

## 📂 Estrutura

```
app/src/main/java/com/example/meumercadogabrielly/MainActivity.java   lógica da tela
app/src/main/res/layout/activity_main.xml                              layout
MeuMercadoGabrielly.zip                                                cópia compactada do projeto (69 arquivos)
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)

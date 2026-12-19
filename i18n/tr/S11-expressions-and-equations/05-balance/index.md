---
title: "Terazi: denklem nedir?"
source: content/S11-expressions-and-equations/05-balance/index.md
source_hash: "ba03ecde"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir pazar satıcısının eski bir terazisi var. Sol kefesine üç torba un ve birer kilogramlık 4 ağırlık koyuyor. Sağ kefesine bir torba un ve birer kilogramlık 10 ağırlık koyuyor. Terazi, @fig:bal-opening içindeki gibi dengede. Bütün un torbaları aynı ağırlıkta. Bir torbanın ağırlığı nedir?

::: figure fig:bal-opening {fig=s11-bal-opening width=0.6}
Her biri $x$ kilogram olan üç torba ve 4 kilogram; bir torba ve 10 kilogramla dengededir. Dengedeki terazi, $3x + 4$ ile $x + 10$ ifadelerinin aynı değere sahip olduğunu söyler. Bu, torbanın yalnızca tek bir ağırlığı için doğrudur.
:::

Dengedeki terazi, resimlerle kurulmuş bir cümledir: “$3x + 4$, $x + 10$ ifadesine eşittir”. Torbanın alabileceği ağırlıkların çoğu için bu cümle yanlıştır ve terazi eğilir. Tek bir ağırlık için doğrudur. Bu bölümde böyle bir cümleyi okumayı, içinde bir sayıyı denemeyi ve onu adım adım cevabı gösteren bir cümleye dönüştürmeyi öğreneceksiniz. Her adım teraziyi dengede tutmalı ve her adım aynı cevapları korumalıdır.

::: note {for=teachers}
Bu bölüm, cildin geri kalanında kullanılan denklem anlamını verir. Bir denklem, bazı sayılar için doğru, bazıları için yanlış olan bir cümledir. Onu çözmek, onu doğru yapan bütün sayıları bulmaktır. Çözümdeki işlemlere, çözüm kümesini korudukları için izin verilir. Bölüm bunu ispatlar. En sık görülen hata, “$=$” işaretini “cevap şudur” diye okumaktır. Bu şekilde okuyan öğrenciler $3 + 4 = 7 + 2 = 9$ gibi zincirler yazar ve $8 = 3 + 5$ ifadesinin ters yazıldığını düşünür. İkinci bir hata, denklemin bir tarafını değiştirip diğerini değiştirmemektir. Üçüncüsü ise iki tarafı da 0 olabilen bir ifadeye bölmektir. Wu [@wu2020] denklemi de aynı biçimde, bir soru olarak ele alır: bu cümle hangi sayılar için doğrudur?
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- “$=$” içeren bir cümlenin doğru olup olmadığına ve bir sayının bir denklemin çözümü olup olmadığına karar vermek;
- bir denklemi teraziyle açıklamak ve küçük bir denklemi iki kefeden de aynı şeyleri alarak çözmek;
- bir denklemin çözüm kümesini, iki çözümü olduğunda, hiç çözümü olmadığında ya da her sayı çözüm olduğunda da yazmak;
- iki tarafa da aynı sayıyı eklemenin ya da iki tarafı da 0 olmayan aynı sayıyla çarpmanın çözümleri neden koruduğunu açıklamak;
- yalnızca bir tarafı değiştiren ya da 0'a bölen bir çözümdeki hatayı bulmak.

## Başlamadan önce

[[expression|İfadeler]]i ve değerlerini bilmeniz gerekir: bir sayıyı bir harfin [[substitution|yerine koymak]] ve [[value-of-expression|ifadenin değeri]]ni hesaplamak. Bölüm 3'ten [[like-terms|benzer terimler]] konusuna ihtiyacınız var, böylece $x + x$ ifadesini $2x$ olarak yazabilirsiniz. Bölüm 4'ten de [[equivalent-expressions|denk ifadeler]] düşüncesine ihtiyacınız var: her sayı için aynı değere sahip iki ifade.

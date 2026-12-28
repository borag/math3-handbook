---
title: Uygulamalar
source: content/T1-elementary-number-theory/04-reciprocity/07-rcp-applications.md
source_hash: "90bac125"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Asallarla ilgili birçok soru, hangi asalların bir polinomun değerlerini böldüğünü sorar. İkinci dereceden polinomlar için karşılıklılık bu soruları bir denklikle cevaplar.

## İkinci dereceden polinomların asal bölenleri

::: proposition prop:rcp-primes-n2-plus-1 (n² + 1, n² − 2 ve n² + n + 1 ifadelerinin asal bölenleri) {lean="none: this library has only the part on n² + 1, not the other two parts"}
$p$ tek sayı olan bir asal olsun.

1. Ancak ve ancak $p \equiv 1 \pmod 4$ ise $p \mid n^2 + 1$ olacak biçimde bir $n$ tam sayısı vardır.
2. Ancak ve ancak $p \equiv \pm 1 \pmod 8$ ise $p \mid n^2 - 2$ olacak biçimde bir $n$ vardır.
3. Ancak ve ancak $p = 3$ ya da $p \equiv 1 \pmod 3$ ise $p \mid n^2 + n + 1$ olacak biçimde bir $n$ vardır.
:::

::: proof
Madde 1 ve madde 2, @thm:qres-supplements teoremini yeniden ifade eder: ancak ve ancak $\left(\frac{a}{p}\right) \neq -1$ ise bir $n$ için $p \mid n^2 - a$ olur. Madde 3 için $3 \mid 1^2 + 1 + 1$ olur. $p > 3$ için $4(n^2 + n + 1) = (2n + 1)^2 + 3$ olur ve $n$, $p$ modülündeki bütün sınıfları gezerken $2n + 1$ de bütün sınıfları gezer. Bu yüzden $p$ asalı bir değeri ancak ve ancak $\left(\frac{-3}{p}\right) = 1$ olduğunda böler. Yasanın kısa biçimine göre $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$ olur ve bu değer ancak ve ancak $p \equiv 1 \pmod 3$ olduğunda 1'dir.
:::

Böylece $3, 7, 13, 21, 31, 43, 57, 73, 91, \dots$ olan $n^2 + n + 1$ sayılarının yalnızca 3 ve $\equiv 1 \pmod 3$ olan asal çarpanları vardır: $21 = 3 \cdot 7$, $57 = 3 \cdot 19$, $91 = 7 \cdot 13$. Öklid'in akıl yürütmesi de $\equiv 1 \pmod 3$ olan sonsuz sayıda asal verir: $P$ bu türden bilinen asalların çarpımı olmak üzere $(3P)^2 + 3P + 1$ sayısının bir asal çarpanı yeni bir asaldır.

@sec:rcp-statement kısmında gördüğümüz gibi, aynısı her $x^2 - a$ için geçerlidir: $p \nmid 2a$ olan bir $p$ asalının bir değeri bölüp bölmediği yalnızca $p$'nin $4|a|$ modülündeki sınıfına bağlıdır. Derecesi 3 ya da daha büyük bir polinom için genel olarak böyle bir kural yoktur. Örneğin $p$ üzerine konan hiçbir denklik koşulu, $x^3 \equiv 2 \pmod p$ denkliğinin üç köke sahip olup olmadığını belirlemez. Gauss, $p \equiv 1 \pmod 3$ için bunun ancak ve ancak $p = a^2 + 27 b^2$ olduğunda gerçekleştiğini buldu. Bu türden sorular sınıf cismi teorisine götürür.

## x² + 3y² biçimindeki asallar

Fermat, $x^2 + y^2$ biçiminde olan ve tek sayı olan asalların $\equiv 1 \pmod 4$ olanlar olduğunu ileri sürdü ve Bölüm 6 bunu ispatlar. Benzer iddiaları $x^2 + 2y^2$ ve $x^2 + 3y^2$ için de ortaya attı. İkincisi için bir $p$ asalı ancak ve ancak $p = 3$ ya da $p \equiv 1 \pmod 3$ olduğunda $x^2 + 3y^2$ biçimindedir. Bir yarısı yasadan çıkar.

$p = x^2 + 3y^2$ ve $p \neq 3$ olsun. $p \mid y$ ise $p \mid x$ olur ve $p^2$, $x^2 + 3y^2 = p$ sayısını böler. Bu yanlıştır. Demek ki $y$, $p$ modülünde tersinir bir elemandır ve $(x y^{-1})^2 \equiv -3$ olur. Dolayısıyla $\left(\frac{-3}{p}\right) = 1$ olur ve yukarıdaki 3. madde gereğince $p \equiv 1 \pmod 3$ olur. Karşıt yön için, $p$ modülünde $-3$'ün bir karekökü ve Thue lemması, Bölüm 6'nın yöntemiyle $x^2 + 3y^2 = p$ verir. Örneğin $7 = 2^2 + 3$, $13 = 1 + 3 \cdot 2^2$, $19 = 4^2 + 3$ ve $31 = 2^2 + 3 \cdot 3^2$'dir.

## Pépin testi

$F_m = 2^{2^m} + 1$ Fermat sayıları $m = 0, \dots, 4$ için $3, 5, 17, 257, 65\,537$'dir. Bunların hepsi asaldır ve Fermat hepsinin asal olduğuna inanıyordu. Euler $F_5 = 641 \cdot 6\,700\,417$ olduğunu buldu. Pépin 1877'de tek bir kuvvet hesaplayan bir test verdi [@pepin1877].

$m \geq 1$ olsun ve $F = F_m$ sayısının asal olduğunu varsayalım. O zaman $F \equiv 1 \pmod 4$ olur ve $2^{2^m} = 4^{2^{m-1}} \equiv 1 \pmod 3$ olduğundan $F \equiv 2 \pmod 3$ olur. Yasaya göre $\left(\frac{3}{F}\right) = \left(\frac{F}{3}\right) = \left(\frac{2}{3}\right) = -1$ olur ve Euler ölçütü şu denkliği verir:
$$
3^{(F-1)/2} \equiv -1 \pmod F.
$$
Bölüm 11 karşıtını ispatlar: bu denklik sağlanıyorsa $F$ asaldır. Yani tek bir kuvvet, başka bir deyişle 3'ün $F$ modülünde art arda $2^m - 1$ kez karesini almak, $F_m$ sayısının asal olup olmadığını belirler. Selfridge ve Hurwitz 1960'ların başında testi $F_{14}$ sayısının bileşik olduğunu göstermek için kullandı ve bir çarpan ancak 2010'da bulundu. Test, bilinen çarpanı olmayan Fermat sayıları için hâlâ kullanılır.

::: check chk:rcp-applications
1. 40'ın altında, tek sayı olan hangi asallar $n^2 + n + 1$ ifadesinin bir değerini böler?
2. 37 ve 43 sayılarını $x^2 + 3y^2$ biçiminde yazın.
3. Pépin denkliğini $F_1 = 5$ ve $F_2 = 17$ için kontrol edin.
:::

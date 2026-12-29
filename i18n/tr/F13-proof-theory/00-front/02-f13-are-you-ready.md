---
title: "Hazır mısınız?"
source: content/F13-proof-theory/00-front/02-f13-are-you-ready.md
source_hash: "706de959"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F2 Mantık, F3 Kümeler Teorisi, F5 Hesaplanabilirlik ve F7 Tip Teorisi kitaplarından kullandığı becerileri yoklar. Testte 15 soru vardır. Onları kalemle ve bilgisayarsız çözün. Çoğu kişiye yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:f13-answers kısmındadır ve her cevap o beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, cevabının adını verdiği kısmı, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce okuyun. Soru 2, 3 ve 9 Bölüm 1 için, Soru 1 ve 13 Bölüm 2 için gereklidir. Soru 5, 6 ve 7 Bölüm 3 için, Soru 10 Bölüm 5 için, Soru 8 Bölüm 6 için gereklidir. Soru 14 ve 15 Bölüm 7 için, Soru 11 Bölüm 8 ve 10 için, Soru 4 ve 12 Bölüm 9 için gereklidir.

## Mantık ve aritmetik

1. $\exists x \, \forall y \, R(x, y) \to \forall y \, \exists x \, R(x, y)$'nin doğal çıkarımda bir türetimini betimleyin. Hangi adımlarda özdeğişken koşulunu kontrol etmelisiniz? Karşıtının türetimi olmadığını gösterin.
2. Peano aritmetiğinin iki aksiyomu $\forall x \, (x + 0 = x)$ ve $\forall x \, \forall y \, (x + S(y) = S(x + y))$ der. Bunlardan $\forall x \, (0 + x = x)$'i ispatlayın. Tümevarım şemasını hangi formüle uygularsınız? Tek tek her $0 + \bar{n} = \bar{n}$ durumu tümevarım gerektirmediği halde tümevarım neden gereklidir?
3. $T$, ek aksiyomu $\neg \mathrm{Con}_{\mathsf{PA}}$ olan Peano aritmetiği olsun. $T$ tutarlı mıdır? Bütün teoremleri doğru mudur? $T$, $\mathsf{PA}$'nın tutarlı olduğunu ispatlar mı?
4. Aritmetiğin diline yeni bir $c$ sabiti ekleyin. Aritmetiğin bütün doğru cümlelerinin ve ayrıca $c > 0$, $c > 1$, $c > 2$ ve böyle süren bütün cümlelerin geçerli olduğu bir yapı bulunduğunu gösterin. Hangi teoremi kullanırsınız?

## Ordinaller

5. $\omega + 1$, $1 + \omega$, $\omega \cdot 2$, $2 \cdot \omega$ ve $(\omega + 1) \cdot \omega$ ordinallerini sıralayın ve hangilerinin eşit olduğunu söyleyin.
6. $(\omega^2 + \omega \cdot 3 + 1) + (\omega^2 \cdot 2 + 5)$ ve $2^{\omega \cdot 2 + 1}$ ordinallerinin Cantor normal biçimini hesaplayın. Hangisi daha büyüktür: $\omega^{\omega} + \omega^3$ mü, $\omega^{\omega} + \omega^2 \cdot 7$ mi? $\omega^{\alpha} = \alpha$ olan en küçük $\alpha$ ordinaline ne denir ve bu ordinal hangi dizinin limitidir?
7. $A$, $\alpha$'nın altındaki ordinallerden oluşan bir küme olsun. Her $\beta < \alpha$ için şunu varsayın: $\beta$'nın altındaki bütün ordinaller $A$'daysa $\beta$ da $A$'dadır. $A$'nın, $\alpha$'nın altındaki bütün ordinalleri içerdiğini ispatlayın. Aynı sonucun yanlış olduğu bir $A$ kümesiyle birlikte doğrusal bir sıralama verin.
8. 10'u kalıtsal 2 tabanında yazın. 10'dan başlayan Goodstein dizisinin sıradaki elemanını hesaplayın. İki sayının her birine ait olan ordinali yazın. Bu, dizinin bittiğini neden gösterir?

## Hesaplanabilirlik

9. Çarpmayı toplamadan, sonra $x \mapsto 2^x$'i çarpmadan ilkel özyinelemeyle tanımlayın. İlkel özyinelemeli olmayan hesaplanabilir bir fonksiyonun adını verin ve bunu görmek için onun hakkında neyin ispatlandığını söyleyin.
10. $K$, $e$ programının $e$ girdisinde durduğu bütün $e$ sayılarının kümesi olsun. $K$'nin hesaplanabilir sayılabilir olduğunu gösterin. Tümleyeni neden hesaplanabilir sayılabilir değildir?
11. Bir $e$ programı için üç ifadeyi ele alın: 0 girdisinde durur, her girdide durur, yalnızca sonlu sayıda girdide durur. Her birini karar verilebilir bir bağıntı üzerinde niceleyicilerle yazın. Hangi $\Sigma_n$ ya da $\Pi_n$ sınıfındadır?
12. Bir program, $x$'i 2'den $x - 1$'e kadar her sayıya bölerek $x$'in asal olup olmadığını test eder. $x$ girdisinin $n$ ikili basamağı vardır. Bu, $n$'nin fonksiyonu olarak, kaç bölme gerektirebilir? Bu, polinom zaman mıdır? Bileşik sayıların kümesinin NP'de olduğunu gösterin.

## İspatlar ve terimler

13. $p \to q, \; q \to r \Rightarrow p \to r$ sekuentini kesme kuralı olmayan sezgici sekuent hesabında türetin. Kesme kuralı ne söyler? $\Rightarrow \bot$ sekuentinin neden kesmesiz bir türetimi yoktur?
14. $p$ bir atom olmak üzere $p \vee \neg p$'nin negatif çevirisini yazın. Sezgici mantığın, $p \vee \neg p$'yi ispatlamadığı halde, bu çeviriyi ispatladığını gösterin.
15. T sisteminde, $R_{\mathbb{N}}$ özyineleyicisiyle, bir sayıyı iki katına çıkaran bir terim yazın. $\underline{2}$ sayı terimindeki değerini hesaplayın. Özyineleyicinin kaç adımına ihtiyacınız vardır?

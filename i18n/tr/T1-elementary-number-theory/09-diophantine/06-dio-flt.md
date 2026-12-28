---
title: Fermat'nın son teoremi
source: content/T1-elementary-number-theory/09-diophantine/06-dio-flt.md
source_hash: "73ce9a4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1637 dolaylarında Fermat, bir kareyi iki kareye ayırmayı soran Diofantos problemini okudu. Kendi nüshasının kenarına, bir küpün iki küpe, daha yüksek bir kuvvetin de aynı kuvvetten iki kuvvete ayrılamayacağını yazdı. Şaşırtıcı bir ispatı olduğunu, ama kenar boşluğunun onu almak için çok dar olduğunu ekledi. Oğlu bu notu 1670'te Diofantos'un bir baskısında yayımladı [@weil1984].

::: definition def:dio-flt (Fermat'nın son teoremi)
Her $n \geq 3$ tam sayısı için $x^n + y^n = z^n$ denkleminin pozitif tam sayılarda çözümü olmadığını söyleyen önermeye **Fermat'nın son teoremi** (Fermat's last theorem) denir.
:::

::: lean def:dio-flt
:::

Fermat'nın genel $n$ için bir ispatı bilinmiyor. $n = 4$ için ispatı, @thm:dio-fermat-four teoremindeki iniştir. @prop:dio-flt4 gereğince $n = 4$ durumunu ve $n = p$ sayısının tek sayı olan bir asal olduğu durumları ele almak yeter. $p \mid n$ ise $n$ için bir çözüm, $x^{n/p}$, $y^{n/p}$, $z^{n/p}$ ile $p$ için bir çözüm verir.

@fig:dio-flt-history içindeki resim, sonraki 358 yıldaki ana adımları gösteriyor.

::: figure fig:dio-flt-history {fig=t1-dio-flt-history width=0.95}
Fermat'nın son teoreminin ölçeksiz bir zaman çizelgesi. Euler'in $n = 3$ durumu Cebir kitabında [@euler1770], Kummer'in düzenli asalları [@kummer1850] içinde, son ispat ise [@wiles1995; @taylorwiles1995] içindedir.
:::

## Tek tek üsler

Euler, $n = 3$ durumunu 1770 tarihli Cebir kitabında ele aldı [@euler1770]. İspatı, $a + b\sqrt{-3}$ biçimindeki sayılarda bir inişle yapılır. Bu biçimdeki küpler hakkında, ispatsız olarak bir olgu kullanır. Bu olgu $\mathbb{Q}(\sqrt{-3})$ tam sayılarının tek türlü çarpanlara ayrılmasını gerektirir. Olgu doğrudur ve Euler'in argümanı tamamlanabilir. 1825 dolaylarında Dirichlet ve Legendre $n = 5$ durumunu, 1839'da Lamé ise $n = 7$ durumunu çözdü. Her yeni üs, yeni ve daha uzun argümanlar gerektirdi.

## Kummer ve siklotomik tam sayılar

$p$ tek sayı olan bir asal ve $\zeta \neq 1$, karmaşık bir $p$. dereceden birim kök olsun. O zaman
$$
x^p + y^p = (x + y)(x + \zeta y)(x + \zeta^2 y) \cdots (x + \zeta^{p - 1} y) .
$$
$\mathbb{Z}[\zeta]$ halkasında tek türlü çarpanlara ayırma olsaydı, @prop:dio-mordell-minus-two önermesindeki gibi bir argüman çok yol alırdı. Ama $p = 23$ için bu geçerli değildir. Kummer argümanı ideal sayılarıyla onardı. 1850'de teoremi her düzenli $p$ asalı için ispatladı. Düzenli asal, $B_2, B_4, \dots, B_{p-3}$ Bernoulli sayılarının hiçbirinin payını bölmeyen asaldır [@kummer1850]. 100'ün altında yalnızca 37, 59 ve 67 düzensizdir. Kummer'in ideal sayıları, T2'deki ideallere yol açtı.

## Wiles'ın ispatı

Son ispat eliptik eğrilerden geçti. 1980'lerde Frey, bir $a^p + b^p = c^p$ çözümünün $y^2 = x(x - a^p)(x + b^p)$ eğrisini vereceğini, bu eğrinin modüler olamayacak kadar garip olduğunu öne sürdü. Ribet bu eğrinin modüler olamayacağını ispatladı. Böylece teorem, $\mathbb{Q}$ üzerindeki her eliptik eğrinin modüler olduğunu söyleyen Taniyama ve Shimura sanısından, bu türdeki yarı kararlı eğriler için çıkacaktı.

Andrew Wiles, Haziran 1993'te Cambridge'deki derslerinde bu durumun bir ispatını duyurdu. Bir adımda bir boşluk ortaya çıktı. Richard Taylor ile birlikte onu 1994'te kapattı ve iki makale 1995'te yayımlandı [@wiles1995; @taylorwiles1995]. T4, eliptik eğrileri, modüler formları ve ispatın ana hatlarını tanıtır.

## Üç farklı üs

Üç üs birbirinden farklı olabildiğinde ne olur? $3^3 + 6^3 = 3^5$ denklemi bir örnektir ve orada üç tabanın hepsi 3 ile bölünür. *Beal sanısı*, bunun rastlantı olmadığını söyler: $x, y, z$ pozitif tam sayıları ve $i, j, k \geq 3$ üsleri için $x^i + y^j = z^k$ ise, bir asal sayı $x$, $y$ ve $z$'nin üçünü de böler. $1 + 2^3 = 3^2$ eşitliğinin gösterdiği gibi, üsler üzerindeki koşul gereklidir.

Bu sanı, $n \geq 3$ için Fermat'nın teoremini içerir. $x^n + y^n = z^n$ ise ve bir $p$ asalı üç sayıyı da bölüyorsa, $x/p$, $y/p$, $z/p$ daha küçük bir çözümdür. Bunu, hiçbir ortak asal kalmayana kadar tekrarlayın; bu, sanıyla çelişir.

Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispat bilinmemektedir. OpenAI'ın 14 Aralık 2026 tarihli bir ön baskısı, bir ispat öne sürüyor [@openai2026db]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

::: check chk:dio-flt
1. $x^6 + y^6 = z^6$ denkleminin bir çözümünün $x^3 + y^3 = z^3$ denkleminin bir çözümünü verdiğini gösterin.
2. $x^3 + y^3$ ifadesini $\zeta = (-1 + \sqrt{-3})/2$ olmak üzere $\mathbb{Z}[\zeta]$ üzerinde çarpanlarına ayırın.
3. @prop:dio-flt4 hangi $n \leq 20$ üslerini çözer?
:::

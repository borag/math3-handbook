---
title: "Üst kuyruklar"
source: content/D4-probabilistic-method/09-janson/07-jsn-limits.md
source_hash: "c9f170d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Janson eşitsizliği bir olay sayımının $0$ olması olasılığını sınırlar; aynı yöntem sayımın beklenen değerinden çok daha küçük olması olasılığını da sınırlar (@exr:jsn-lower-tail). Sayımın beklenen değerinden çok daha büyük olması olasılığı üzerine hiçbir şey söylemez. Bu kısım bu üst kuyruğun neden daha zor olduğunu gösterir ve bölümün ele almadıklarını sayar.

## Üçgen sayımının üst kuyruğu

$X$, $G(n, p)$'nin üçgenlerinin sayısı olsun; @ex:jsn-triangles örneğindeki gibi $\mu = \binom{n}{3} p^3$ ve $\Delta = 3(n - 3) p^2 \mu$ olsun. @exr:jsn-lower-tail içindeki alt kuyruk sınırı, sabit bir $t \in (0, 1]$ için şunu verir:
$$ \mathbb{P}\big( X \le (1 - t) \mu \big) \le \exp\Big( -\frac{t^2 \mu^2}{2 (\mu + \Delta)} \Big) = \exp\big( -\Theta\big( \min(n^3 p^3, \, n^2 p) \big) \big) . $$
Sabit bir $\eta > 0$ ile $X \ge (1 + \eta) \mu$ üst kuyruğu için bu biçimde hiçbir sınır geçerli değildir. Küçük bir köşe kümesi birçok üçgen taşıyabilir. $s$ köşe $\binom{s}{3} \ge \eta \mu$ olan bir klik oluşturuyorsa $X \ge (1 + \eta)\mu$ olması olasıdır. Bu, $np$ mertebesinde bir $s$ gerektirir ve kliğin olasılığı $p^{\binom{s}{2}} = e^{-\Theta(n^2 p^2 \ln(1/p))}$'dir. $0 < a < 1$ olmak üzere $p = n^{-a}$ için bu, alt kuyruğun sınırından çok daha büyüktür.

S. Janson ve A. Ruciński bu probleme kötü şöhretli üst kuyruk adını verdi ve onun için kullanılan yöntemleri karşılaştırdı [@jansonrucinski2002]. Sabit bir $a \in (0, 1)$ ile $p = n^{-a}$ ve sabit bir $\eta > 0$ için yanıt şudur:
$$ -\ln \mathbb{P}\big( X \ge (1 + \eta) \mu \big) = \Theta\big( n^2 p^2 \ln n \big) . $$
Olasılık üzerine üst sınırı 2012'de S. Chatterjee [@chatterjee2012] ve ondan bağımsız olarak B. DeMarco ve J. Kahn [@demarcokahn2012] ispatladı. Olasılık üzerine alt sınır, yukarıdaki kliktir. Demek ki aynı sayımın iki kuyruğunun üsleri farklı mertebelerdedir.

## Bağımsız değişkenlerin polinomları

$X$ sayımı, ayrıtların göstergelerinin $3$. dereceden bir polinomudur. J. H. Kim ve V. Vu, böyle polinomların üst kuyruğu için, kısmi türevlerinin beklenen değerleri cinsinden bir sınır ispatladı [@kimvu2000]. Üçgen sayımı için sınırları yukarıdaki yanıttan zayıftır, ama katsayıları negatif olmayan, sabit dereceli her polinoma uygulanır.

## Bölümün ele almadıkları

Poisson paradigmasının nicel bir biçimi vardır. Stein ve Chen yöntemi, sabit bir $n$ için, bir sayımın dağılımı ile bir Poisson dağılımı arasındaki toplam varyasyon uzaklığını sınırlar. Seyrek bir rastgele çizgenin kromatik sayısı güçlü biçimde yoğunlaşır: E. Shamir ve J. Spencer onun az sayıda değer aldığını [@shamirspencer1987], T. Łuczak da $a > 5/6$ olan $p = n^{-a}$ için iki değer aldığını gösterdi [@luczak1991]. D18 Rastgele Çizgeler cildi bu konuları ve $G(n, p)$'nin evrimini ele alır.

::: check chk:jsn-limits
1. $p = n^{-1/3}$ için, üçgen sayımının iki kuyruğunun $n^2 p$ ve $n^2 p^2 \ln n$ üslerini karşılaştırın.
2. $s$ köşeli bir klik kaç üçgen içerir?
3. Janson eşitsizliği neden $\mathbb{P}(X \ge 2\mu)$'yü sınırlamaz?
:::

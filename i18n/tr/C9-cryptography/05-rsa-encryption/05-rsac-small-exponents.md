---
title: Küçük gizli üsler
source: content/C9-cryptography/05-rsa-encryption/05-rsac-small-exponents.md
source_hash: "8039ef54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:zn-power-cost gereğince şifre çözme $N$ modülünde yaklaşık $2 \log_2 d$ çarpmaya mal olur. Bu yüzden küçük bir $d$ şifre çözmeyi hızlandırır ve bir tasarımcı önce $d$'yi seçip ondan $e$'yi hesaplayabilir. Wiener, $d$ yaklaşık $N^{1/4}$'ün altında olduğunda bunun ölümcül olduğunu gösterdi: $d$'yi bulmak için açık anahtar yeter [@wiener1990]. Araç, T1 Bölüm 7'deki sürekli kesirler teorisidir. Bu kısımda $\varphi(N) = (p - 1)(q - 1)$'dir ve $d$, Wiener'in makalesindeki gibi, $e$'nin $\varphi(N)$ modülündeki bir tersidir. $\lambda_C(N)$, $\varphi(N)$'yi böldüğü için böyle bir $d$ de şifreyi çözer.

## Rasyonel sayılar için Legendre ölçütü

$e/N$ kesri rasyoneldir ve T1, Legendre ölçütünü yalnızca irrasyonel sayılar için ispatlar (@thm:cfr-legendre-criterion). Bu yüzden önce rasyonel durumu ispatlıyoruz. Yakınsayanlar, @def:cfr-partial-quotient içindeki açılım için @def:cfr-convergent ile tanımlananlardır.

::: lemma lem:rsac-legendre-rational (Legendre ölçütü, rasyonel durum)
$x$ bir rasyonel sayı, $a$ ve $b$ ise $b \ge 1$ ve $\gcd(a, b) = 1$ olan tam sayılar olsun. $|x - a/b| < 1/(2b^2)$ ise $a/b$, $x$'in bir yakınsayanıdır.
:::

::: proof
$x = a/b$ ise $a/b$, $x$'in son yakınsayanıdır. Aksi hâlde $\varepsilon = \pm 1$ ve $0 < \theta < 1/2$ ile $x - a/b = \varepsilon \theta / b^2$ yazın. @prop:cfr-rational-finite gereğince $a/b$'nin basit sürekli kesir olarak iki $[a_0; a_1, \ldots, a_n]$ açılımı vardır ve uzunlukları 1 farklıdır. $(-1)^n = \varepsilon$ olanı seçin. $p_i/q_i$, @thm:cfr-recurrence içindeki gibi onun yakınsayanları olsun. @prop:cfr-determinant gereğince $p_n/q_n$, $q_n \ge 1$ ile en sade biçimdedir, bu yüzden $p_n = a$ ve $q_n = b$ olur. Ayrıca $q_{n-1} \le q_n$'dir: $n = 0$ için bu $0 \le 1$'dir, $n \ge 1$ için ise $a_n \ge 1$ olan $q_n = a_n q_{n-1} + q_{n-2}$ eşitliğinden çıkar.

$\omega = 1/\theta - q_{n-1}/q_n$ alın. O zaman $\omega > 2 - 1 = 1$ olur. $x$ rasyonel olduğu için $\theta$ ve $\omega$ da rasyoneldir. $t = \omega$ ile @thm:cfr-recurrence ve @prop:cfr-determinant gereğince şu geçerlidir:
$$ [a_0; a_1, \ldots, a_n, \omega] - \frac{p_n}{q_n} = \frac{\omega p_n + p_{n-1}}{\omega q_n + q_{n-1}} - \frac{p_n}{q_n} = \frac{p_{n-1} q_n - p_n q_{n-1}}{q_n(\omega q_n + q_{n-1})} = \frac{(-1)^n}{q_n(\omega q_n + q_{n-1})} . $$
$\omega$'nın seçimi $q_n(\omega q_n + q_{n-1}) = q_n^2/\theta$ verir, bu yüzden sağ taraf $\varepsilon\theta/b^2$'dir ve $x = [a_0; a_1, \ldots, a_n, \omega]$ olur.

$\omega = [b_0; b_1, \ldots, b_m]$, $\omega$'nın açılımı olsun. $\omega > 1$ olduğu için $b_0 \ge 1$'dir. $m \ge 1$ ise açılım $b_m \ge 2$ ile biter; $m = 0$ ise $b_0 = \omega > 1$ bir tam sayıdır, bu yüzden $b_0 \ge 2$'dir. @def:cfr-continued-fraction içindeki özyineleme ve $n$ üzerinden tümevarım gereğince $x = [a_0; a_1, \ldots, a_n, b_0, \ldots, b_m]$ olur. Bu, son elemanı en az 2 olan bir basit sürekli kesirdir; bu yüzden @prop:cfr-rational-finite içindeki teklik gereğince $x$'in açılımıdır. $n$ numaralı yakınsayanı $p_n/q_n = a/b$'dir.
:::

## Wiener teoremi

::: theorem thm:rsac-wiener (Wiener)
$q < p < 2q$ asalları için $N = pq$ olsun. $1 < e < \varphi(N)$ ve $d \ge 1$ olsun ve bir $k$ tam sayısı için $ed = 1 + k\varphi(N)$ olsun. $d < N^{1/4}/3$ ise $\gcd(k, d) = 1$'dir ve $k/d$, $e/N$'nin bir yakınsayanıdır.
:::

::: proof
$e > 1$ olduğu için $ed > 1$, dolayısıyla $k \ge 1$'dir. $ed - k\varphi(N) = 1$ olduğu için $\gcd(k, d) = 1$'dir. $e < \varphi(N)$ olduğu için $k\varphi(N) = ed - 1 < \varphi(N) d$, dolayısıyla $k < d$ olur.

$q < p < 2q$'dan $q < \sqrt N$ ve $q^2 > N/2$ elde ederiz, bu yüzden $p = N/q < \sqrt{2N}$ ve $p + q - 1 < (\sqrt 2 + 1)\sqrt N < 3\sqrt N$ olur. Şimdi $N - \varphi(N) = p + q - 1$'dir, bu yüzden şu geçerlidir:
$$ kN - ed = k(N - \varphi(N)) - 1 = k(p + q - 1) - 1 . $$ {#eq:rsac-wiener-gap}
Bu en az $2k - 1 > 0$'dır ve $3k\sqrt N$'den küçüktür. $Nd$'ye bölün ve $k < d$'yi kullanın:
$$ 0 < \frac{k}{d} - \frac{e}{N} < \frac{3k}{d\sqrt N} < \frac{3}{\sqrt N} . $$
$d < N^{1/4}/3$ varsayımı $9d^2 < \sqrt N$ verir, bu yüzden $3/\sqrt N < 1/(3d^2) < 1/(2d^2)$ olur. $a = k$ ve $b = d$ ile @lem:rsac-legendre-rational gereğince $k/d$ kesri $e/N$'nin bir yakınsayanıdır.
:::

Saldırgan $k$ ve $d$'yi bilmez, ama her yakınsayanı test edebilir. $k/d$ doğru yakınsayansa $\varphi(N) = (ed - 1)/k$'dir ve $p$ ile $q$, şu denklemin kökleridir:
$$ X^2 - (N - \varphi(N) + 1)X + N = 0 , $$ {#eq:rsac-wiener-quadratic}
çünkü $p + q = N - \varphi(N) + 1$ ve $pq = N$'dir.

::: algorithm alg:rsac-wiener (Wiener saldırısı)
1. girdi: $N = pq$ olan bir $(N, e)$ açık anahtarı
2. $e/N$'nin kısmi bölümlerini @alg:cfr-expand ile, $k_i/d_i$ yakınsayanlarını @thm:cfr-recurrence ile hesaplayın
3. $i = 0, 1, 2, \ldots$ için:
4. $\quad$ $k_i = 0$ ya da $k_i \nmid e d_i - 1$ ise: sonraki $i$'ye geçin
5. $\quad$ $\varphi' := (e d_i - 1)/k_i$, $s := N - \varphi' + 1$ ve $D := s^2 - 4N$
6. $\quad$ $D < 0$ ise ya da $D$ bir kare değilse: sonraki $i$'ye geçin
7. $\quad$ $r := \sqrt D$, $P := (s + r)/2$ ve $Q := (s - r)/2$
8. $\quad$ $P$ ve $Q$, $1 < Q$ ve $PQ = N$ olan tam sayılarsa: $d_i$, $P$ ve $Q$ döndürün
9. “başarısız” döndürün
:::

Döndürülen sonuç her zaman doğrudur. $1 < Q \le P$ ile $PQ = N$ ise $\{P, Q\} = \{p, q\}$'dur, bu yüzden $\varphi' = N - (P + Q) + 1 = \varphi(N)$ ve $e d_i \equiv 1 \pmod{\varphi(N)}$ olur. @thm:rsac-wiener varsayımları altında saldırı, en geç $k/d$ yakınsayanında, gerçekten bir sonuç döndürür. Yakınsayanların sayısı küçüktür: $q_n = a_n q_{n-1} + q_{n-2} \ge 2q_{n-2}$'dir, bu yüzden $q_n \ge 2^{(n-1)/2}$ olur ve bütün paydalar en çok $N$'dir. Demek ki en çok $2\log_2 N + 2$ yakınsayan vardır ve her test birkaç çarpmaya ve bir tam sayı kareköküne mal olur. Saldırı $\log N$ cinsinden polinom zamanda çalışır.

@thm:rsac-wiener ve @alg:rsac-wiener birlikte **Wiener saldırısı**dır (Wiener's attack): küçük bir gizli üssün, $e/N$'nin yakınsayanlarından elde edilmesi.

::: example ex:rsac-wiener (Örnek modülde Wiener saldırısı)
$N = 1\,032\,247 = 1019 \cdot 1013$ alın; o zaman $q < p < 2q$ ve $N^{1/4}/3 \approx 10.62$'dir. Anahtarın sahibi $d = 7$ seçer, bu da $e = 588\,695$ ve $k = 4$ verir. Açık anahtar $(1\,032\,247, 588\,695)$'tir. $e/N$'nin açılımı $[0; 1, 1, 3, 17, 1, 6, \ldots]$ diye başlar ve 15 kısmi bölümü vardır. Yakınsayanlar $0/1$, $1/1$, $1/2$, $4/7$, $69/121$ diye başlar.

- $k_0 = 0$ olduğu için $0/1$ atlanır.
- $1/1$, $\varphi' = 588\,694$, $s = 443\,554$ ve bir kare olmayan $D = 196\,736\,021\,928$ verir.
- $1/2$, $\varphi' = 1\,177\,389$, $s = -145\,141$ ve bir kare olmayan $D = 21\,061\,780\,893$ verir. (Ayrıca $\varphi' > N$'dir, hiçbir $\varphi(N)$ böyle olamaz.)
- $4/7$, $\varphi' = (7 \cdot 588\,695 - 1)/4 = 1\,030\,216$, $s = 2032$ ve $D = 2032^2 - 4N = 36$ verir. Bu yüzden $r = 6$, $P = 1019$ ve $Q = 1013$ olur.

Saldırı $d = 7$'yi ve çarpanları döndürür. İspatın öngördüğü gibi $kN - ed = 4 \cdot 2031 - 1 = 8123$ ve $|e/N - 4/7| = 8123/7\,225\,729 \approx 0.00112$'dir; bu, $1/(2 \cdot 7^2) \approx 0.0102$'nin epeyce altındadır. @fig:rsac-convergents ilk yakınsayanların uzaklıklarını gösterir.
:::

::: figure fig:rsac-convergents {fig=c9-rsac-convergents width=0.9}
$e/N = 588\,695/1\,032\,247$'nin ilk sekiz $p_i/q_i$ yakınsayanı, logaritmik bir ölçekte. Noktalar $|e/N - p_i/q_i|$ uzaklığını gösterir; $1/(2q_i^2)$ eğrisi Legendre ölçütünün sınırıdır. Uzaklık hızla düşer ve $i = 3$'te yakınsayan $4/7 = k/d$'dir; orada @alg:rsac-wiener testi başarılı olur.
:::

@thm:rsac-wiener içindeki sınır yeterlidir, gerekli değildir. $10.62$'nin üzerindeki $d = 13$ ile aynı modül $e = 396\,237$ ve $k = 5$ verir. $e/N$'nin yakınsayanları $0/1$, $1/2$, $1/3$, $2/5$, $3/8$, $5/13$'tür ve $5/13$'teki test yine $s = 2032$'yi ve çarpanları verir. $d = 27$ ile modül $e = 763\,123$ ve $k = 20$ verir. Şimdi $|e/N - 20/27| \approx 0.00146$'dır, bu da $1/(2 \cdot 27^2) \approx 0.00069$'un üzerindedir. Yakınsayanların paydaları $1, 1, 3, 4, 23, 280, \ldots$'dir ve 27 bunların arasında değildir, bu yüzden saldırı başarısız olur. Bu üç durum bir program çalıştırılarak kontrol edildi.

Boneh'in derlemesinin aktardığına göre Boneh ve Durfee sonradan kafes yöntemleriyle sınırı $d < N^{0.292}$'ye yükselttiler [@boneh1999]. Bundan çıkan ders daha güvenli bir sınır değil, tam boyutlu bir $d$'dir. Şubat 2023 tarihli FIPS 186-5 imza standardı RSA anahtarları için, $n$, $N$'nin bit uzunluğu olmak üzere, $2^{n/2} < d < \lambda_C(N)$ olmasını ister. $e$'nin tersinin daha küçük olduğu ender durumda yeni asallar ister [@fips1865]. NIST'in 25 Aralık 2026'da ziyaret edilen sayfasında bu standart son sürümdür.

## N modülünde küçük kökler

Küçük bir $e$ başka bir saldırıya yol açar. @sec:rsac-textbook kısmında $m^3$ küpü üç modülün çarpımından küçüktü, bu yüzden bir tam sayı olarak ortaya çıktı. Coppersmith çok daha genel bir araç buldu [@coppersmith1997]. Onu Boneh'in derlemesindeki biçimiyle ifade ediyoruz [@boneh1999]. $d$ anlamını korusun diye derece $\delta$ ile gösterilir.

::: proposition prop:rsac-coppersmith (Coppersmith)
$N$ bir tam sayı ve $f \in \mathbb{Z}[x]$, derecesi $\delta$ olan monik bir polinom olsun. $\epsilon \ge 0$ ve $X = N^{1/\delta - \epsilon}$ olsun. $N$ ve $f$ verildiğinde, $|x_0| < X$ ve $f(x_0) \equiv 0 \pmod N$ olan bütün $x_0$ tam sayılarını bulan bir algoritma vardır. Çalışma süresine, $w = \min(1/\epsilon, \log_2 N)$ olmak üzere, $O(w)$ boyutlu bir kafes üzerinde kafes indirgeme algoritması LLL'nin tek bir çalıştırması egemendir.
:::

Algoritma $N$'nin hiçbir çarpanını gerektirmez. İspatı, $N^{m - v} x^u f(x)^v$ polinomlarından bir kafes kurar ve kısa bir vektör bulur; bu vektör, tam sayılar üzerinde $x_0$ kökü olan bir polinom verir. Coppersmith ispatı makalesinde verir [@coppersmith1997]; Boneh'in derlemesinin Kısım 4.1'i onu Howgrave-Graham'a ait daha basit bir biçimde ana hatlarıyla anlatır [@boneh1999]. Burada yalnızca önermeyi kullanıyoruz. $\epsilon = 0$ ile boyut $O(\log N)$'dir, bu yüzden süre $\log N$ ve $\delta$ cinsinden polinomdur.

$e = 3$ olan RSA için kullanımı doğrudandır. Saldırganın bir mesajın $x_0$ parçası dışında tamamını bildiğini varsayalım: $m_0$ bilinmek ve $|x_0| < N^{1/3}$ olmak üzere $m = m_0 + x_0$. O zaman katsayıları $N$ modülüne indirgenmiş $f(x) = (m_0 + x)^3 - c$, derecesi 3 olan monik bir polinomdur ve $f(x_0) \equiv 0 \pmod N$ olur. Önerme $x_0$'ı bulur. Demek ki $e = 3$ ile, bilinen sabit bir biçimi olan bir mesaj, bilinmeyen bitleri uzunluğunun üçte birinden kısa tek bir blok oluşturuyorsa korunmaz (@exr:rsac-partial-message). Håstad'ın, @sec:rsac-textbook kısmında adı geçen ilişkili mesajlara saldırısı bir başka kullanımdır. İki saldırı da saldırganın bildiği bir yapısı olan bir mesaj gerektirir. @sec:rsac-padding kısmındaki gibi rastgele bir dolgu bu yapıyı ortadan kaldırır.

::: pitfall pit:rsac-small-d (Sınır bir güvenlik çizgisi değildir)
@thm:rsac-wiener teoremini “$N^{1/4}/3$'ün üzerindeki bir $d$ güvenlidir” diye okumak çekicidir. Yukarıdaki $d = 13$ durumu saldırının sınırın üzerinde de başarılı olabileceğini gösterir ve kafes yöntemleri $N^{0.292}$'ye kadar daha ileri gider [@boneh1999]. $d$'yi sabit bir $e$'nin tersi olarak alın, böylece $d$ tam boyutlu olur; hız için @ex:rsac-crt-form içindeki Çin kalan biçimini kullanın.
:::

::: check chk:rsac-small-exponents
1. $N = 1\,032\,247$ için $d = 9$, $d = 10$ ve $d = 11$'den hangileri @thm:rsac-wiener teoreminin $d < N^{1/4}/3$ varsayımını sağlar?
2. @ex:rsac-wiener içinde $1/2$ yakınsayanı $\varphi' = 1\,177\,389$ verir. Test onu neden herhangi bir karekökten önce reddedebilir?
3. $e = 3$ ve 2048 bitlik $N$ ile @prop:rsac-coppersmith bir mesajın yaklaşık kaç bilinmeyen bitini bulabilir?
:::

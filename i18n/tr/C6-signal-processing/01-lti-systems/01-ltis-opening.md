---
title: "Gürültülü bir kaydı yumuşatmak"
source: content/C6-signal-processing/01-lti-systems/01-ltis-opening.md
source_hash: "eebeed2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ayrık zamanlı sinyaller

::: definition def:ltis-signal (Ayrık zamanlı sinyaller)
Ayrık zamanlı bir [sinyal]{.idx}, bir $x \colon \mathbb{Z} \to \mathbb{C}$ fonksiyonudur. Değerlerini köşeli parantezlerle, $x[n]$ biçiminde yazar, $n$'ye zaman, $x[n]$'ye örnek deriz. Yalnızca sonlu sayıda örneği $0$'dan farklıysa sinyal [sonlu]{.idx}dur. $x$'in [enerji]{.idx}si $\sum_n \lvert x[n] \rvert^2$'dir; bu, bir sayı ya da $\infty$'dur. $1 \le p < \infty$ için $\ell^p$, $\lVert x \rVert_p = \big( \sum_n \lvert x[n] \rvert^p \big)^{1/p}$ değeri sonlu olan sinyallerin uzayıdır. $\ell^\infty$ uzayı sınırlı sinyalleri içerir; burada $\lVert x \rVert_\infty = \sup_n \lvert x[n] \rvert$'dir. $S$ kaydırması bir sinyali bir adım geciktirir: $(Sx)[n] = x[n-1]$.
:::

::: lean def:ltis-signal
:::

Bu kitapta, bir bölüm başka bir şey söylemedikçe, $\ell^p$ karmaşık değerli $\ell^p(\mathbb{Z})$ demektir. Bu, $\mathbb{Z}$ üzerindeki sayma ölçüsünün $L^p$ uzayıdır. Demek ki Hölder ve Minkowski eşitsizlikleri geçerlidir ve $\ell^p$ bir [[banach-space]] olur. Sonlu enerjili sinyaller $\ell^2$'dekilerdir; $\ell^2$, $\langle x, y \rangle = \sum_n \overline{x[n]}\, y[n]$ ile bir Hilbert uzayıdır.

Başka bir şey söylenmeden bütün $n \in \mathbb{Z}$ üzerinden yazılan bir toplam mutlak yakınsar, dolayısıyla terimlerinin sırası önemli değildir. $0$ zamanında başlayan bir kayıt, $n < 0$ için $x[n] = 0$ alınarak $\mathbb{Z}$ üzerinde bir sinyal olur. Kayıtlar gerçektir, ama $e^{i\omega n} = \cos \omega n + i \sin \omega n$ ile çalışmak, iki parçasıyla çalışmaktan daha kolaydır.

## Bir ton girer, aynı ton çıkar

Üç yumuşatıcı yan yana şunlardır:
$$ \begin{gathered} y[n] = \frac{x[n-1] + x[n] + x[n+1]}{3}, \qquad y[n] = \frac{x[n-1] + 2 x[n] + x[n+1]}{4}, \\[4pt] y[n] = 0.9\, y[n-1] + 0.1\, x[n] . \end{gathered} $$ {#eq:ltis-three}
Üçüncü satır $y[n]$'yi yalnızca $y[n-1]$ bilindiğinde verir. $0$ zamanından başlayan bir kayıt için durgun hâlden, yani $n < 0$ için $y[n] = 0$ ile başlar ve $y[0], y[1], \dots$ değerlerini sırayla hesaplarız.

İkinci yumuşatıcıya $x[n] = e^{i\omega n}$ tonunu verin. Burada $\omega$, örnek başına radyan cinsinden frekanstır. $x[n-1] = e^{-i\omega} x[n]$ ve $x[n+1] = e^{i\omega} x[n]$ olduğundan şu geçerlidir:
$$ y[n] = \Big( \frac14 e^{-i\omega} + \frac12 + \frac14 e^{i\omega} \Big) e^{i\omega n} = \frac{1 + \cos \omega}{2}\, e^{i\omega n} = \cos^2\!\Big( \frac{\omega}{2} \Big)\, e^{i\omega n} . $$ {#eq:ltis-cos-squared}
Çıktı, $n$'ye bağlı olmayan bir sayıyla çarpılmış aynı tondur. Yavaş bir ton neredeyse hiç değişmeden geçer. En hızlı tonda $\omega = \pi$'dir ve bu ton $1, -1, 1, -1, \dots$ olur. Yumuşatıcı onu giderir.

Üç komşunun ortalaması $\frac13(1 + 2\cos\omega)$ sayısını verir. $\omega = \pi$'de bu $-\frac13$'tür. Demek ki en hızlı tonun üçte biri, ters işaretle, geçer.

Özyineleme için $y[n] = c\, e^{i\omega n}$'yi deneriz. Denklem $c = 0.9\, c\, e^{-i\omega} + 0.1$ olmasını ister, dolayısıyla
$$ c = \frac{0.1}{1 - 0.9\, e^{-i\omega}} . $$ {#eq:ltis-recursion-factor}
Bu sayı $\omega = 0$'da $1$, $\omega = \pi$'de $\frac{0.1}{1.9} = \frac{1}{19}$'dur. Arada gerçek değildir. $\lvert c \rvert$ büyüklüğü tonun ne kadar büyük, açısı ise ne kadar geç çıktığını söyler.

::: example ex:ltis-smoothers (Bir kayıt üzerinde üç yumuşatıcı)
@fig:ltis-smoothers içindeki kayıt $x[n] = \cos \frac{2\pi n}{100} + w[n]$'dir. $w[n]$'ler, ortalaması $0$ ve standart sapması $0.4$ olan bağımsız normal rastgele sayılardır. Çıktıları kosinüsle, $100 \le n < 400$ olan 300 örnek üzerinde karşılaştırıyoruz. Kaydın ortalama karesel hatasının karekökü $0.386$'dır. Üç komşunun ortalaması bunu $0.217$'ye, $\frac14, \frac12, \frac14$ ağırlıkları $0.229$'a indirir. Özyineleme $0.350$ verir. Ama bu hatanın çoğu gecikmedir: 8 örnek kaydırılmış kosinüse göre hata $0.128$'dir.

Sinyalin tonunda $\omega = \frac{2\pi}{100}$'dür. Orada @eq:ltis-recursion-factor sayısının büyüklüğü $0.859$, açısı $-0.507$'dir. Demek ki çıktı $0.507/\omega = 8.07$ örnek gecikir ve yüksekliği $\%86$'ya iner.
:::

## İki ortak özellik

::: definition def:ltis-lti (Doğrusal zamanla değişmeyen sistem)
$V$, $S(V) = V$ olan bir sinyaller vektör uzayı olsun. $V$ üzerinde bir [sistem]{.idx}, $V$'den sinyallere bir $T$ dönüşümüdür. Bütün $x \in V$'ler için $T(Sx) = S(Tx)$ olan doğrusal bir $T$ dönüşümüne **doğrusal zamanla değişmeyen sistem** (linear time-invariant system) denir.
:::

::: lean def:ltis-lti
:::

Doğrusal, bir girdiyi parçalara ayırıp çıktıları toplayabileceğimiz demektir. Zamanla değişmeyen ise, girdideki bir gecikmenin çıktıyı aynı süre geciktirdiği ve başka hiçbir şeyi değiştirmediği demektir. *Doğrusal zamanla değişmeyen* yerine kısaca DZD yazarız.

İlk iki yumuşatıcı bütün sinyallerin uzayı üzerinde DZD'dir. Özyineleme, bir zamandan önce $0$ olan sinyallerin $V$ uzayı üzerinde DZD'dir; bu zaman sinyale bağlı olabilir. Girdi bir adım geç gelirse durgun hâlden yapılan bütün hesap bir adım geç yürür.

$y[n] = x[n]^2$ sistemi zamanla değişmez, ama doğrusal değildir. $y[n] = x[2n]$ sistemi her iki örnekten birini tutar. Doğrusaldır, ama zamanla değişmeyen bir sistem değildir: $x = Sz$ için $z[2n - 1]$ verir, oysa geciktirilmiş çıktı $z[2n - 2]$'dir.

Bir ton frekansını neden korur? $e_\omega[n] = e^{i\omega n}$ tonu $S e_\omega = e^{-i\omega} e_\omega$ eşitliğini sağlar, dolayısıyla kaydırmanın bir [[eigenvector|özvektörüdür]]. O zaman uzayı $e_\omega$'yı içeren bir $T$ DZD sistemi için $S(Te_\omega) = T(Se_\omega) = e^{-i\omega}\, Te_\omega$ olur. Demek ki $y = Te_\omega$, bütün $n$'ler için $y[n-1] = e^{-i\omega} y[n]$, yani $y[n] = y[0]\, e^{i\omega n}$ eşitliğini sağlar. Kısım 1.5 her frekans için $y[0]$ sayısını hesaplar.

::: check chk:ltis-opening
1. Üç yumuşatıcının her birine $x[n] = \cos \pi n$ verin. Ne çıkar?
2. $0 \le \omega \le \pi$ olan hangi $e^{i\omega n}$ tonu için üç komşunun ortalamasının çıktısı $0$'dır? Bu tonun bir periyodunda kaç örnek vardır?
3. $y[n] = n\, x[n]$ doğrusal mıdır? Zamanla değişmeyen bir sistem midir?
:::

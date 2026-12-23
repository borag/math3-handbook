---
title: "Polinomlardan kodlar"
source: content/D5-coding-theory/07-reed-solomon-bch/01-rsb-opening.md
source_hash: "e5f3fd71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki nokta bir doğruyu belirler, $k$ nokta da derecesi $k$'den küçük olan bir polinomu belirler. Grafiğin $k$'den çok noktasını gönderirsek fazlalık olur ve grafik bazı hatalara dayanabilir.

::: example ex:rsb-f13 (Bir kübik polinomda iki hata)
@fig:rsb-opening içindeki polinom, $\mathbb{F}_{13}$ üzerinde $f = x^3 + 3x^2 + 1$'dir. $1, 2, \dots, 12$'deki değerleri şunlardır:
$$ 5, \ 8, \ 3, \ 9, \ 6, \ 0, \ 10, \ 3, \ 11, \ 1, \ 5, \ 3 . $$
Alıcı, $x = 4$'te 9 yerine 2, $x = 9$'da 11 yerine 6 alır. Kübik $f$, alınan 12 değerin 10'uyla uyuşur. Derecesi en çok 3 olan başka bir polinom $f$ ile en çok 3 noktada uyuşur. Demek ki alınan değerlerin en çok $3 + 2 = 5$ tanesiyle uyuşur ve $f$ dışında iyi bir aday yoktur.
:::

## Seçilmiş noktalardaki değerler

::: definition def:rsb-evaluation (Değerlendirme kodu)
$\alpha_1, \dots, \alpha_n$, $\mathbb{F}_q$'nun birbirinden farklı elemanları, $L$ de $\mathbb{F}_q[x]$'in bir alt uzayı olsun. $L$'nin bu noktalardaki **değerlendirme kodu** (evaluation code) şudur:
$$ \{ (f(\alpha_1), f(\alpha_2), \dots, f(\alpha_n)) : f \in L \} \subseteq \mathbb{F}_q^n . $$
:::

::: lean def:rsb-evaluation
:::

Noktalar birbirinden farklıdır, dolayısıyla $n \le q$'dur. 0 elemanı nokta olarak alınabilir. $f \mapsto (f(\alpha_1), \dots, f(\alpha_n))$ dönüşümü doğrusaldır, dolayısıyla bir değerlendirme kodu doğrusal bir koddur. Derecesi $n$'den küçük bütün polinomların uzayı için kod, interpolasyon gereğince $\mathbb{F}_q^n$'dir: her kelime, derecesi $n$'den küçük olan tek bir [[interpolating-polynomial|interpolasyon polinomuna]] aittir (@prop:dual-lagrange). Demek ki uzunluğu $n \le q$ olan her doğrusal kod bir değerlendirme kodudur. İyi olanlar $L$'nin iyi bir seçiminden gelir.

Bu bölümde “derecesi $k$'den küçük” sözü 0 polinomunu da kapsar.

::: algorithm alg:rsb-encode (Değerlendirmeyle kodlama)
1. girdi: $\alpha_1, \dots, \alpha_n$ noktaları, sıfırdan farklı $v_1, \dots, v_n$ çarpanları ve bir $m_0, \dots, m_{k-1}$ iletisi
2. $i = 1, \dots, n$ için:
3. $y \leftarrow 0$ olsun, sonra $j = k - 1, \dots, 0$ için $y \leftarrow y \alpha_i + m_j$ olsun
4. $c_i \leftarrow v_i y$
5. çıktı: $c$
:::

::: lean alg:rsb-encode
:::

Çarpanlar Kısım 7.2'de gelir ve burada hepsi 1'dir. 3. adım Horner kuralıdır. `examples/D5/rs` içindeki `Encode` fonksiyonu $\mathbb{F}_q$'da en çok $kn$ toplama ve $(k + 1) n$ çarpma kullanır.

::: check chk:rsb-opening
1. $\mathbb{F}_5$ üzerinde derecesi en çok 1 olan bir polinomun $1, 2, 3$'teki değerleri $4, 2, 0$'dır. 4'teki değerini bulun.
2. @ex:rsb-f13 örneğinde aynı argüman kaç yanlış değere izin verebilir?
3. Sabit polinomların $n$ noktadaki değerlendirme kodu hangi koddur?
:::

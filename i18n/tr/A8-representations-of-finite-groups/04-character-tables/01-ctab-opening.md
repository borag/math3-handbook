---
title: "S4'ün tablosu"
source: content/A8-representations-of-finite-groups/04-character-tables/01-ctab-opening.md
source_hash: "afd0724e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir grubun tablosu

$G$, eşlenik sınıfları $C_1, \dots, C_r$ olan sonlu bir grup olsun ve $g_i \in C_i$ seçelim. @thm:chor-basis gereğince $G$'nin tam olarak $r$ indirgenemez karakteri $\chi_1, \dots, \chi_r$ vardır. Bir karakter her sınıf üzerinde sabittir, bu yüzden $g_1, \dots, g_r$'deki değerleri onun tamamını içerir.

::: definition def:ctab-table (Karakter tablosu)
Elemanları $X_{ij} = \chi_i(g_j)$ olan $r \times r$'lik $X$ matrisine $G$'nin **karakter tablosu** (character table) denir. Satırları indirgenemez karakterler, sütunları sınıflardır. $\chi_1 = 1$ ve $C_1 = \{1\}$ alırız; bu yüzden birinci satırın bütün elemanları $1$'dir ve birinci sütun dereceleri içerir. Sınıf büyüklükleri sütunların üstüne ya da altına yazılır.
:::

::: lean def:ctab-table
:::

Tablo, satırların ve sütunların sırasına bağlıdır, başka hiçbir şeye bağlı değildir. Her satır, sınıflar üzerinde bir fonksiyondur ve $C_i$'den $g_i$'nin seçimi onu değiştirmez. Satırların bir permütasyonu ile sütunların bir permütasyonu iki tablodan birini ötekine dönüştürüyorsa ve sütun permütasyonu sınıf büyüklüklerini koruyorsa iki tablo aynıdır.

## S4'ün sınıfları

$S_n$'de iki permütasyon ancak ve ancak devir tipleri aynı ise eşleniktir (@thm:alt-conjugacy). Demek ki $S_4$'ün beş sınıfı vardır, $4$'ün her bölüntüsü için bir sınıf. Büyüklüklerini @prop:alt-class-size verir.

| devir tipi | $1^4$ | $2\,1^2$ | $2^2$ | $3\,1$ | $4$ |
|---|---|---|---|---|---|
| eleman | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
| sınıf büyüklüğü | $1$ | $6$ | $3$ | $8$ | $6$ |

Büyüklüklerin toplamı $24$'tür. Demek ki $S_4$'ün beş indirgenemez karakteri vardır ve @cor:chor-sum-squares gereğince bunların derecelerinin karelerinin toplamı $24$'tür.

## Satır satır tablo

Satırları, temsillerin bir listesi olmadan, üç kaynaktan buluruz: yazabildiğimiz karakterler, @thm:chor-irreducibility teoreminin $\langle \chi, \chi \rangle = 1$ testi ve düzenli karakter.

İlk iki satır $1$ ve $\operatorname{sgn}$ doğrusal karakterleridir. Üçüncüsü için $\pi$, bir permütasyonun $\{1, 2, 3, 4\}$ üzerindeki sabit noktalarını saysın. $\pi$ beş sınıf üzerinde $4, 2, 0, 1, 0$ değerlerini alır. O zaman $\chi_3 = \pi - 1$, $3, 1, -1, 0, -1$ değerlerini alır ve
$$ \langle \chi_3, \chi_3 \rangle = \frac{1}{24}\left(9 + 6 \cdot 1 + 3 \cdot 1 + 8 \cdot 0 + 6 \cdot 1\right) = 1 . $$
Demek ki $\chi_3$ indirgenemezdir. $\chi_3' = \operatorname{sgn} \cdot \chi_3$ çarpımı, @prop:chor-constructions gereğince işaretle tensör çarpımının karakteridir. $3, -1, -1, 0, 1$ değerlerini alır. Aynı toplamla normu $1$'dir ve $\chi_3$'ten farklıdır, dolayısıyla dördüncü bir indirgenemez karakterdir.

Buraya kadarki dereceler $1, 1, 3, 3$'tür ve $1 + 1 + 9 + 9 = 20$ olur. Beşinci karakter $\chi_2$'nin $d$ derecesi $d^2 = 24 - 20 = 4$'ü sağlar, dolayısıyla $d = 2$'dir. Değerleri için düzenli karakteri kullanırız. @cor:chor-regular gereğince her $g \ne 1$ için $\sum_\chi \chi(1)\chi(g) = 0$ olur. Eksik terim için çözülünce bu şöyle okunur:
$$ \chi_2(g) = -\tfrac{1}{2}\left(1 + \operatorname{sgn}(g) + 3\chi_3(g) + 3\chi_3'(g)\right) \qquad (g \ne 1) . $$
$(1\ 2)$'de bu $-\frac{1}{2}(1 - 1 + 3 - 3) = 0$ verir. $(1\ 2)(3\ 4)$'te $-\frac{1}{2}(1 + 1 - 3 - 3) = 2$ verir. $(1\ 2\ 3)$'te $-\frac{1}{2}(1 + 1) = -1$, $(1\ 2\ 3\ 4)$'te ise $-\frac{1}{2}(1 - 1 - 3 + 3) = 0$ verir. Demek ki $\chi_2$, $2, 0, 2, -1, 0$ değerlerini alır.

| | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
|---|---|---|---|---|---|
| büyüklük | $1$ | $6$ | $3$ | $8$ | $6$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\operatorname{sgn}$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |
| $\chi_2$ | $2$ | $0$ | $2$ | $-1$ | $0$ |
| $\chi_3$ | $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $\chi_3'$ | $3$ | $-1$ | $-1$ | $0$ | $1$ |

Bu, Bölüm 3, Kısım 4'ün tablosudur. Orada $\chi_2$ üçgenin düzleminden ve $S_4 \to S_3$ dönüşümünden gelmişti, burada ise öteki satırlardan geldi. @fig:ctab-opening içindeki küp $\chi_3'$ satırını verir. Bir yüz ekseni etrafındaki yarım dönüşün izi $-1$, çeyrek dönüşün izi $1$, bir köşegen etrafındaki üçte birlik dönüşün izi $0$'dır.

## Okumak istediklerimiz

Her eleman gerçektir. Her permütasyon tersiyle eşleniktir, çünkü ikisinin devir tipi aynıdır; bu yüzden @prop:chor-basic gereğince $\chi(g) = \chi(g^{-1}) = \overline{\chi(g)}$ olur. Gerçek elemanlar tam sayı olmayabilir. $A_5$'in her elemanı da tersiyle eşleniktir, ama $A_5$'in Kısım 4.5'teki tablosunda $(1 + \sqrt{5})/2$ elemanı vardır. $A_4$'ün Kısım 4.4'teki tablosunda gerçek olmayan elemanlar vardır.

Bölümün geri kalanı, tablonun başka neler söylediğini sorar. Satırlar dereceleri, böylece $24 = \sum \chi(1)^2$ mertebesini şimdiden söyler. Kısım 4.2 sınıf büyüklüklerini sütunlardan okur. Kısım 4.3, $1 \subset V_4 \subset A_4 \subset S_4$ normal alt gruplarını satırlardan okur.

::: check chk:ctab-opening
1. $\langle \chi_2, \chi_3 \rangle$'ü tablodan hesaplayın.
2. $\operatorname{sgn} \cdot \chi_2 = \chi_2$ olduğunu gösterin.
3. Hangi satırlar $(1\ 2)(3\ 4)$'te $\chi(1)$ değerini alır?
:::

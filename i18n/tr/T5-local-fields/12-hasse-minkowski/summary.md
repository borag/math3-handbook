---
title: "Özet"
source: content/T5-local-fields/12-hasse-minkowski/summary.md
source_hash: "5103a1e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $a, b \in \mathbb{Q}^\times$ için Hilbert sembollerinin bütün yerler üzerinden çarpımı $1$'dir (@thm:lhmk-product-formula). Bu, iki tamamlayıcı yasasıyla birlikte Gauss'un karşılıklılık yasasıdır. Demek ki bir koniğin kötü yerlerinin sayısı çift sayıdır ve bir yer hiçbir kontrol gerektirmez (@cor:lhmk-one-place).
- İşaretlerin sonlu sayıda yer dışında hepsi $1$ ise, işaretlerin çarpımı $1$ ise ve her yerin kendi çözümü varsa, bütün yerlerdeki sembolleri verilen bir rasyonel sayı vardır (@thm:lhmk-given-symbols). İspat zayıf yaklaşımı ve bir Dirichlet asalını kullanır.
- $\mathbb{Q}$ üzerindeki bir kuadratik formun, ancak ve ancak $\mathbb{R}$'de ve her $\mathbb{Q}_p$'de bir sıfırı varsa rasyonel bir sıfırı vardır (@thm:lhmk-hasse-minkowski). Rankı en az $5$ olan belirsiz işaretli bir formun her zaman bir sıfırı vardır (@cor:lhmk-meyer).
- Bir form $\mathbb{Q}$ üzerinde bir sayıyı ancak ve ancak her yerde temsil ediyorsa temsil eder (@cor:lhmk-represents). İki form $\mathbb{Q}$ üzerinde ancak ve ancak her yerde denkse denktir (@thm:lhmk-equivalence). @thm:lhmk-existence hangi değişmezlerin ortaya çıktığını söyler.
- Bir $n \geq 1$ tam sayısı, ancak ve ancak $4^a(8b + 7)$ biçiminde değilse üç karenin toplamıdır (@thm:lhmk-three-squares). Davenport ve Cassels'in lemması rasyonel bir çözümü bir tam sayı çözüme dönüştürür (@lem:lhmk-davenport-cassels).
- $2y^2 = x^4 - 17z^4$ denkleminin bütün yerlerde çözümleri vardır, $\mathbb{Q}$'da ise hiç yoktur (@thm:lhmk-lind-reichardt). Demek ki ilke, derecesi $4$ olan denklemler için geçersizdir.
- $\mathbb{Z}$ üzerindeki iki form $\mathbb{R}$ üzerinde ve her $\mathbb{Z}_p$ üzerinde denk olup $\mathbb{Z}$ üzerinde denk olmayabilir (@prop:lhmk-genus-example).
- Sonlu sayıda işaret, bir formun rasyonel bir sıfırı olup olmadığını belirler (@alg:lhmk-decide) ve bir iniş, bir koniğin bir sıfırını bulur (@alg:lhmk-conic).

## Semboller

Bu bölümde $v$ bir asal ya da $\infty$'dur ve $Q$, $\mathbb{Q}$ üzerinde bir kuadratik formdur.

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Q}_\infty$ | $\infty$ yerindeki tamlama olarak $\mathbb{R}$ cismi | bölümün giriş sayfası |
| $(a, b)_v$ | $\mathbb{Q}_v$'deki Hilbert sembolü | @sec:lhmk-product-formula |
| $e(u)$ | $u \in \mathbb{Z}_2^\times$ için $\frac{u - 1}2$'nin $2$ modülündeki sınıfı | @sec:lhmk-product-formula |
| $o(u)$ | $u \in \mathbb{Z}_2^\times$ için $\frac{u^2 - 1}8$'in $2$ modülündeki sınıfı | @sec:lhmk-product-formula |
| $d(Q)$ | diskriminant, $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$'de bir sınıf | bölümün giriş sayfası |
| $\varepsilon_v(Q)$ | $Q$'nun $\mathbb{Q}_v$ üzerindeki Hasse değişmezi | bölümün giriş sayfası |

## Hangi koşullar kalır?

| Rank | Gerçek yer | Kontrol edilecek asallar | Açıklama |
| --- | --- | --- | --- |
| rank $2$ | işaretler farklı | $2$ ve bir katsayıyı bölen bütün asallar | $-d(Q)$ bir kare olmalıdır |
| rank $3$ | işaretler farklı | $2$ ve bir katsayıyı bölen bütün asallar | bir yer serbesttir |
| rank $4$ | işaretler farklı | $2$ ve bir katsayıyı bölen bütün asallar | sıfır yalnızca $d(Q)$'nun bir kare olduğu yerde eksik olabilir |
| rank $5$ ya da daha büyük | işaretler farklı | hiçbiri | Meyer teoremi |

## “Bütün yerlerde” neyi belirler?

| Soru | Bütün yerlerdeki cevap yeter mi? | Nerede |
| --- | --- | --- |
| $\mathbb{Q}$ üzerindeki bir kuadratik formun sıfırı | evet | @thm:lhmk-hasse-minkowski |
| $\mathbb{Q}$ üzerindeki bir kuadratik formun değeri | evet | @cor:lhmk-represents |
| $\mathbb{Q}$ üzerinde formların denkliği | evet | @thm:lhmk-equivalence |
| $\mathbb{Z}$ üzerinde formların denkliği | hayır | @prop:lhmk-genus-example |
| derecesi $3$ ya da $4$ olan bir denklemin sıfırı | hayır | @sec:lhmk-failure |

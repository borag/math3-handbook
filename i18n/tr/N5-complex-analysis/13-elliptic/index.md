---
title: Eliptik fonksiyonlar
source: content/N5-complex-analysis/13-elliptic/index.md
source_hash: "049366ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sin z$ ve $e^{z}$ fonksiyonları tek bir doğrultu boyunca kendini yineler: $e^{z + 2\pi i} = e^z$. Sabit olmayan bir tam fonksiyon iki bağımsız doğrultu boyunca kendini yineleyemez, çünkü bir paralelkenar üzerinde sınırlı olurdu ve böylece bütün $\mathbb{C}$ üzerinde de sınırlı olurdu. Meromorf bir fonksiyon yineleyebilir. @fig:ell-opening içindeki resim, böyle bir fonksiyonun kendini yinelediği $m \omega_1 + n \omega_2$ noktalarından oluşan ızgarayı ve ızgaranın bütün değerleri taşıyan bir hücresini gösteriyor.

::: figure fig:ell-opening {fig=n5-ell-opening width=0.6}
Bir $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ kafesi, bir $P$ temel paralelkenarı (taralı) ve bu paralelkenarın kafes noktaları kadar ötelenmiş bazı kopyaları. Bir eliptik fonksiyon, $z$ noktasında ve her $z + \omega$, $\omega \in \Lambda$ noktasında aynı değeri alır.
:::

Bu fonksiyonlara eliptik denir, çünkü ilk olarak bir elipsin uzunluğunu veren integrallerin ters fonksiyonları olarak ortaya çıkmışlardır. Kuram üç konuyu birleştirir: fonksiyonları veren karmaşık analiz, fonksiyonların sağladığı $y^2 = 4x^3 - g_2 x - g_3$ kübik denklemini veren cebir ve fonksiyonları sınıflandıran kafeslerin aritmetiği. Bir sarkacın salınımı, bir elipsin uzunluğu ve bir kübik eğri üzerindeki grup yasası tek bir fonksiyondan, Weierstrass $\wp$ fonksiyonundan çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eliptik fonksiyonlar üzerine Liouville teoremlerini ifade etmek ve kullanmak: kutbu olmayan fonksiyon sabittir, rezidüler toplamı $0$'dır ve sıfırların ve kutupların sayıları eşittir;
- $\wp$ fonksiyonunu kafes toplamıyla tanımlamak, Laurent serisini bulmak ve diferansiyel denklemini türetmek;
- $z \mapsto (\wp(z), \wp'(z))$ dönüşümünün toru neden bir kübik eğri üzerine örten biçimde gönderdiğini açıklamak ve eğri üzerinde noktaları toplamak;
- tam eliptik integralleri ve bir sarkacın periyodunu aritmetik-geometrik ortalama yardımıyla hesaplamak;
- kafesleri, ölçekleme farkıyla, modüler grup ve $j$-değişmezi yardımıyla betimlemek.

## Ön koşullar

Bölüm şunları kullanır: Liouville teoremi (@thm:cif-liouville), Laurent serileri ve kutuplar (@thm:laur-laurent, @def:laur-pole, @def:laur-meromorphic), rezidü teoremi (@thm:res-residue-theorem) ve argüman ilkesi (@thm:argp-argument-principle). Üst yarı düzlemin Möbius dönüşümleri Bölüm 9'dan gelir (@def:conf-mobius).

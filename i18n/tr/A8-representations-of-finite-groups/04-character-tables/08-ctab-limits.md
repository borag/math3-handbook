---
title: "Tablo neleri bilir"
source: content/A8-representations-of-finite-groups/04-character-tables/08-ctab-limits.md
source_hash: "c5cfa038"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tablonun verdikleri

Artık $G$'nin karakter tablosunun, sütunlardan bulunan sınıf büyüklükleriyle birlikte, neler söylediğini listeleyebiliriz.

- $|G| = \sum_\chi \chi(1)^2$ mertebesi, sınıf sayısı ve her sınıfın büyüklüğü (@thm:ctab-column-orthogonality).
- Her normal alt grup, mertebesi ve hangi normal alt grupların hangilerini içerdiği (@thm:ctab-normal-subgroups).
- Bir normal alt gruba göre her $G/N$ bölüm grubunun tablosu (@prop:ctab-lift).
- Merkez (@prop:ctab-centre) ve indeksiyle birlikte komütatör alt grubu (@prop:ctab-derived).
- Sınıf sabitleri ve birbiriyle değişmeli ikililerin sayısı (@thm:ctab-class-constants, @prop:ctab-commuting-pairs).
- $G$'nin değişmeli, basit ya da çözülebilir olup olmadığı.

$G/G'$ değişmelileştirmesinin yalnızca mertebesi değil, izomorfizma farkıyla kendisi de belirlidir. Doğrusal karakterler, fonksiyonların çarpımı altında bir grup oluşturur ve tablo, iki satırın çarpımının hangi satır olduğunu gösterir. Bu grup, $G/G' \to \mathbb{C}^\times$ homomorfizmalarının grubudur. Bir $C_m$ devirli grubu için bu homomorfizmalar grubu yine mertebesi $m$ olan bir devirli gruptur ve sonlu bir değişmeli grup devirli grupların bir çarpımıdır. Demek ki doğrusal karakterlerin grubu $G/G'$'ye izomorftur.

Çözülebilirlik bir argüman gerektirir. $G$'nin normal alt gruplarının bir $1 = N_0 \subset N_1 \subset \dots \subset N_m = G$ zincirine, her $|N_{t}/N_{t-1}|$ bir asal kuvvet ise asal kuvvet zinciri diyelim. Tablo bütün normal alt grupları ve mertebelerini verdiğinden, böyle bir zincirin var olup olmadığını gösterir. $G$'nin ancak ve ancak böyle bir zincir varsa çözülebilir olduğunu iddia ediyoruz. Zincir varsa her çarpan, mertebesi asal kuvvet olan bir gruptur ve böyle bir grup çözülebilirdir. Çözülebilir grupların genişlemeleri çözülebilirdir, bu yüzden $G$ çözülebilirdir.

Tersine, $G$ çözülebilir olsun. $G$'nin normal alt gruplarının, $G$'nin başka bir normal alt grubuyla inceltilemeyen bir zincirini seçelim. O zaman her $M = N_t/N_{t-1}$ çarpanı, $G/N_{t-1}$ çözülebilir grubunun bir minimal normal alt grubudur. Komütatör alt grubu $M'$, $G/N_{t-1}$'de normaldir ve $M$'den küçüktür, dolayısıyla $M' = 1$'dir ve $M$ değişmelidir. $|M|$'yi bölen bir $q$ asalı için, $M$'nin $x^q = 1$ olan elemanları, Cauchy teoremi gereğince $1$'den farklı bir normal alt grup oluşturur. Demek ki bu, $M$'nin tamamıdır ve $|M|$, $q$'nun bir kuvvetidir.

$S_4$ için $1 \subset V_4 \subset A_4 \subset S_4$ zincirinin çarpanlarının mertebeleri $4$, $3$ ve $2$'dir. $A_5$ için zincir yoktur, çünkü tek normal alt gruplar $1$ ve $A_5$'tir.

## Tablonun vermedikleri

Tablo grubu belirlemez. @prop:ctab-d4-q8 gereğince $D_4$ ve $Q_8$'in tablosu aynıdır. Sınıfların eşlemesinde, mertebesi $2$ olan $s$ yansıması, mertebesi $4$ olan $j$ ile aynı sütunda durur. Demek ki tablo elemanların mertebelerini vermez. Mertebesi $2$ olan elemanların sayısını vermez, normal olmayan alt grupları da vermez.

Eksik olan, kuvvet dönüşümüdür: $g$'nin sınıfını $g^l$'nin sınıfına gönderen dönüşüm. $D_4$'te her yansımanın karesi $1$, $Q_8$'de $j$'nin karesi $-1$'dir. İki kuvvet dönüşümü farklıdır, bu yüzden tablolar, kuvvet dönüşümleriyle birlikte, $D_4$ ile $Q_8$'i birbirinden ayırt eder. Büyük grupların basılı tabloları, örneğin sonlu gruplar Atlas'ı, tabloyla birlikte kuvvet dönüşümlerini de kaydeder. Kısım 4.7'nin algoritması bunları 1. adımda hesaplar.

## İki matris grubu

$\mathrm{SL}_2(\mathbb{F}_3)$ ve $\mathrm{GL}_2(\mathbb{F}_3)$ grupları, tablonun ne kadar uzağa ulaştığını gösterir. $\mathrm{GL}_2(\mathbb{F}_3)$ grubunun mertebesi $48$'dir ve $8$ sınıfı vardır. Merkezi $\{\pm I\}$'dır ve $\mathbb{F}_3^2$'nin dört doğrusu üzerindeki etki yoluyla $\mathrm{GL}_2(\mathbb{F}_3)/\{\pm I\} \cong S_4$ olur. Kısım 4.7'nin programı $1, 1, 2, 2, 2, 3, 3, 4$ derecelerini verir. Beş satırın çekirdeği $-I$'yı içerir ve bunlar $S_4$'ün beş satırının yükseltmeleridir. Dereceleri $2$, $2$ ve $4$ olan öteki üçü sadıktır ve $4 + 4 + 16 = 48 - 24$'tür. Sadık satırların ikisi, mertebesi $8$ olan elemanlarda $\pm i\sqrt{2}$ değerlerini alır, dolayısıyla bu tabloda gerçek olmayan elemanlar vardır.

$\mathrm{SL}_2(\mathbb{F}_3)$ alt grubunun mertebesi $24$'tür, $7$ sınıfı vardır ve $\{\pm I\}$'ya göre bölüm grubu $A_4$'tür. @exr:ctab-sl2f3, $1, 1, 1, 2, 2, 2, 3$ derecelerini bu olgulardan bulur. Mertebesi $S_4$'ünkiyle aynıdır, sınıf sayısı farklıdır. Demek ki bu iki grubu birinci sütun ayırt eder.

::: check chk:ctab-limits
1. $\mathrm{GL}_2(\mathbb{F}_3)$'ün kaç doğrusal karakteri vardır ve komütatör alt grubunun mertebesi nedir?
2. $A_4$ için bir asal kuvvet zinciri bulun.
3. Mertebesi $8$ olan bir grupta mertebesi $4$ olan elemanların sayısı tablodan okunur mu?
:::

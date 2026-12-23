---
title: "Witt tasarımları ve grupları"
source: content/D5-coding-theory/11-assmus-mattson/06-asm-witt.md
source_hash: "1a401d4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Parametreleri aynı olan iki tasarım, noktaların adlarından daha fazlasında farklı olabilir. Tasarımların bir izomorfizması, iki nokta kümesi arasında, birincinin bloklarının kümesini ikincininkinin üzerine gönderen birebir örten bir fonksiyondur. Bir otomorfizma, bir tasarımın kendisiyle bir izomorfizmasıdır.

::: theorem thm:asm-witt (Witt tasarımlarının tekliği) {lean="none: the uniqueness of the Witt designs is not in Mathlib; the proof is long"}
Herhangi iki $S(5, 8, 24)$ Steiner sistemi izomorftur, herhangi iki $S(5, 6, 12)$ Steiner sistemi de izomorftur. Aynısı $S(4, 7, 23)$ için ve $S(4, 5, 11)$ için geçerlidir.
:::

Bunu ispatlamıyoruz. E. Witt onu 1938'de ispatladı [@witt1938]; parametreleri bu dört parametre takımından biri olan bir sisteme **Witt tasarımı** (Witt design) denir. Önceki kısma göre Golay kodları dördünü de içerir. @fig:asm-table bu bölümün tasarımlarını listeler.

::: figure fig:asm-table {fig=d5-asm-table width=1}
Kodlardan tasarımlar: parametreler, blokların $b$ sayısı ve noktaların bir blokta bulunan $k/v$ kesri. Koyu çubuklu tasarımlar için $\lambda = 1$'dir ve bunlar Steiner sistemleridir; dört Witt tasarımının yıldızı vardır.
:::

## Mathieu grupları

$S(5, 8, 24)$'ün otomorfizma grubu $M_{24}$ Mathieu grubudur. Bu aynı zamanda $\mathcal{G}_{24}$'ün otomorfizma grubudur. Nedeni, kodun otomorfizmalarının oktadları oktadlara göndermesi ve, bir programın doğruladığı gibi, oktadların kodu germesidir. Grubun eleman sayısı şudur:
$$ |M_{24}| = 244823040 = 24 \cdot 23 \cdot 22 \cdot 21 \cdot 20 \cdot 48 $$ {#eq:asm-m24}
Bu sayı [@macwilliams1977] kaynağındandır. Grup, farklı noktalardan oluşan her sıralı 5'liyi başka her birine gönderebilir [@havlicek2001] ve verilen beş noktayı tam olarak 48 eleman sabit bırakır.

$S(5, 6, 12)$'nin otomorfizma grubu $M_{12}$ Mathieu grubudur. Farklı noktalardan oluşan herhangi iki sıralı 5'li için, elemanlarından tek bir tanesi birinciyi ikinciye gönderir [@havlicek2001]. Demek ki $|M_{12}| = 12 \cdot 11 \cdot 10 \cdot 9 \cdot 8 = 95\,040$. Bu, tasarımın grubudur. $\mathcal{G}_{12}$ kodunu koruyan dönüşümler harflerin işaretlerini de değiştirebilir, dolayısıyla daha büyük bir grup oluştururlar.

::: example ex:asm-count-systems (Kaç kopya)
12 nokta üzerindeki simetrik grup, noktaları bunlar olan bütün $S(5, 6, 12)$ sistemlerinin kümesi üzerinde etki eder. @thm:asm-witt gereğince bir tek yörünge vardır ve bir sistemin sabitleyeni onun otomorfizma grubudur. Demek ki @thm:act-orbit-stabilizer gereğince verilen 12 nokta üzerinde $12!/95\,040 = 5040$ sistem vardır. Aynı yolla, herhangi ikisi izomorfsa, ki bunu @exr:asm-seven-unique ispatlar, verilen yedi nokta üzerinde $7!/168 = 30$ tane $S(2, 3, 7)$ sistemi vardır.
:::

$t < k < v$ olmak üzere, $t = 4$ ve $t = 5$ için Steiner sistemleri seyrektir. 2001'de $S(5, 6, 12)$ hakkında bir makale, $t > 3$ olan yalnızca sonlu sayıda sistemin biliniyor göründüğünü, $t > 5$ olan hiçbirinin bilinmediğini söyledi [@havlicek2001]. Sonraki kısım neyin değiştiğini anlatır.

::: check chk:asm-witt
1. $M_{24}$'ün kaç elemanı verilen bir oktadı kendisinin üzerine gönderir? $M_{24}$'ün her oktadı başka her oktadın üzerine gönderebilmesini kullanın.
2. Verilen 24 nokta üzerinde kaç $S(5, 8, 24)$ Steiner sistemi vardır? Cevabı bir bölme işlemi olarak verin.
3. Konumların bir permütasyonu, $S(5, 6, 12)$'nin 132 bloğunun her birini bir bloğa gönderir ve $1, 2, 3, 4, 5$ noktalarını sabit bırakır. Bu hangi permütasyondur?
:::

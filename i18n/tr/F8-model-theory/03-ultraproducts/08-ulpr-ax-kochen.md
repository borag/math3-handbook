---
title: İki tür yerel cisim
source: content/F8-model-theory/03-ultraproducts/08-ulpr-ax-kochen.md
source_hash: "8d0b85a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki cisim ailesi birbirine benzer ve karakteristikleri farklıdır. Bu kısım James Ax ve Simon Kochen'in, bir cümlenin büyük asallar için bunlar arasında hiçbir fark görmediğini söyleyen bir teoremini ifade eder. Teoremi ispatlamıyoruz; en ünlü kullanımını betimliyoruz.

## Eldeli ve eldesiz basamaklar

*$p$-adik sayıların* $\mathbb{Q}_p$ cismi $\mathbb{Q}$'yu içerir. Elemanlarının her birinin bir açılımı vardır:
$$ \sum_{k \geq m} c_k p^k , \qquad m \in \mathbb{Z}, \quad c_k \in \{0, 1, \dots, p - 1\} . $$
Açılım, baştaki sıfırlar farkıyla tektir ve sonsuza kadar sürebilir. Toplama ve çarpma elde aktararak yapılır. Örneğin $-1 = (p - 1) + (p - 1) p + (p - 1) p^2 + \cdots$ olur, çünkü bu açılımla $1$'in toplamının bütün basamakları 0'dır. Cismin karakteristiği 0'dır. T2 onu kurar.

$\mathbb{F}_p((t))$ cismi *formal Laurent serilerinden* oluşur:
$$ \sum_{k \geq m} c_k t^k , \qquad m \in \mathbb{Z}, \quad c_k \in \mathbb{F}_p . $$
Bunlar polinomlar gibi, elde olmadan toplanır ve çarpılır. Cismin karakteristiği $p$'dir. $m \geq 0$ olan açılımlar iki cisimde de bir halka oluşturur; bu halkaya *değerleme halkası* denir. Birinci cisimde bu halka $\mathbb{Z}_p$, ikincisinde $\mathbb{F}_p[[t]]$'dir.

$\mathcal{L}$, halkaların dili ile anlamı değerleme halkası olan bir tekli bağıntı sembolünden oluşan dil olsun.

::: theorem thm:ulpr-ax-kochen (Ax ve Kochen) {lean="none: the theorem is stated without proof, and Mathlib does not have it"}
$U$, asal sayıların kümesi üzerinde esas olmayan bir ultrafiltre olsun. O zaman $\mathcal{L}$-yapıları olarak
$$ \prod_p \mathbb{Q}_p / U \equiv \prod_p \mathbb{F}_p((t)) / U . $$
:::

Teorem [@axkochen1965] makalesindendir. [@kruckman2013, Kısım 5.2] onu süreklilik hipotezi altında, alıntılanan iki lemmayla ispatlar ve Ek B'de hipotezden nasıl kaçınılacağını ana çizgileriyle anlatır. Ultrafiltreler olmadan teorem şunu söyler: her $\mathcal{L}$-cümlesinin, sonlu sayıda $p$ dışında bütün $p$ için, $\mathbb{Q}_p$ ve $\mathbb{F}_p((t))$ içindeki doğruluk değeri aynıdır. Gerçekten de bir $\sigma$ cümlesinin doğruluk değerleri sonsuz sayıda $p$ için farklıysa $\sigma$ ya da $\neg \sigma$, sonsuz bir $S$ kümesindeki bütün $p$ için $\mathbb{Q}_p$ içinde doğru ve $\mathbb{F}_p((t))$ içinde yanlıştır. @prop:ulpr-minus-one önermesindeki gibi, $S \in U$ olan, esas olmayan bir $U$ vardır ve iki ultraçarpım denk değildir. Öbür yön Łoś teoremidir.

İstisnaların sayısı cümleye bağlıdır. Bir $q$ asalı için @ex:ulpr-characteristic örneğindeki $\chi_q$ cümlesi $\mathbb{F}_q((t))$ içinde doğru, $\mathbb{Q}_q$ içinde yanlıştır, dolayısıyla $q$ onun için bir istisnadır.

## Çok değişkenli formlar

$d$. dereceden bir *form*, her tek terimlisinin toplam derecesi $d$ olan bir polinomdur. $(0, \dots, 0)$ onun bir sıfırıdır ve öbür her sıfırına *aşikâr olmayan* sıfır denir. Emil Artin, $\mathbb{Q}_p$ üzerinde $d^2$'den çok değişkenli $d$. dereceden bir formun her zaman aşikâr olmayan bir sıfırı olduğu sanısını ortaya attı.

::: corollary cor:ulpr-artin (Büyük asallar için Artin sanısı) {lean="none: it follows from the theorem of Ax and Kochen, which is stated without proof"}
Her $d \geq 1$ için asalların öyle bir sonlu $P(d)$ kümesi vardır ki her $p \notin P(d)$ asalı için, $\mathbb{Q}_p$ üzerinde $d^2$'den çok değişkenli $d$. dereceden her formun $\mathbb{Q}_p$ içinde aşikâr olmayan bir sıfırı vardır.
:::

Sonuç, ispatlamadığımız iki teoremden çıkar. Serge Lang, her $p$ için, $\mathbb{F}_p((t))$ üzerinde $d^2$'den çok değişkenli $d$. dereceden bir formun aşikâr olmayan bir sıfırı olduğunu gösterdi [@lang1952]. Şimdi $d$'yi sabit tutalım. Tam olarak $d^2 + 1$ değişkenli formlara bakmak yeter, çünkü öbür değişkenlerin yerine $0$ koyabiliriz. Böyle bir formun sabit, sonlu sayıda katsayısı vardır. Dolayısıyla bir $\sigma_d$ cümlesi, bu formların her birinin aşikâr olmayan bir sıfırı olduğunu söyler. Lang'a göre $\sigma_d$ her $\mathbb{F}_p((t))$ içinde doğrudur ve Ax ve Kochen teoremi gereğince sonlu sayıda $p$ dışında bütün $p$ için $\mathbb{Q}_p$ içinde doğrudur.

Hiçbir cümle bütün dereceler hakkında birden konuşmaz, bu yüzden sonlu $P(d)$ kümesi $d$'ye bağlıdır. Ondan vazgeçilemez. Guy Terjanian, $\mathbb{Q}_2$ üzerinde yalnızca aşikâr sıfırı olan, 18 değişkenli 4. dereceden bir form buldu [@terjanian1966]. $18 > 16$ olduğundan 2 asalı $P(4)$ içindedir ve sanı, Artin'in ifade ettiği biçimiyle yanlıştır. [@heathbrown2010] makalesinin girişine bakın.

::: check chk:ulpr-ax-kochen
1. $\mathbb{Q}_p$ içinde $1 + (p - 1)$'in açılımı nedir ve $\mathbb{F}_p((t))$ içinde $1 + (p - 1)$ toplamı nedir?
2. Teorem neden büyük $p$ için $\mathbb{Q}_p \equiv \mathbb{F}_p((t))$ demez?
3. $\sigma_d$, $\mathbb{Q}_p$ içinde doğru olsun. Bu $p$ için Artin sanısının hangi parçası geçerlidir?
:::

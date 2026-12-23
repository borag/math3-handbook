---
title: "Üreteç matrisleri"
source: content/D5-coding-theory/02-linear-codes/02-lcod-generator.md
source_hash: "7356d5b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tabanını bildiğimizde bir alt uzayı biliriz. Taban vektörlerini bir matrisin satırları olarak yazarız.

::: definition def:lcod-generator (Üreteç matrisi)
$k \ge 1$ olan bir $[n, k]_q$ kodu $C$'nin bir **üreteç matrisi** (generator matrix), $\mathbb{F}_q$ üzerinde, satırları $C$'nin bir tabanını oluşturan $k \times n$ boyutlu bir $G$ matrisidir.
:::

::: lean def:lcod-generator
:::

Demek ki $C$, $G$'nin [[row-space|satır uzayıdır]] (@def:row-space) ve $G$'nin rankı $k$'dir. Bir ileti, bir $m \in \mathbb{F}_q^k$ satırıdır ve kodlayıcı $mG$'yi, yani satırların $m_1, \dots, m_k$ katsayılı bileşimini hesaplar. Satırlar bir taban olduğu için bu dönüşüm $\mathbb{F}_q^k$'den $C$'ye doğrusal, birebir örten bir dönüşümdür.

İkili bir $[400, 200]$ kodunun $2^{200}$ kod kelimesi vardır, ama üreteç matrisi $200 \cdot 400 = 80\,000$ bittir, bu da 10 kilobayttır. Bir iletiyi kodlamak için en çok 200 satır toplarız.

::: example ex:lcod-hamming-generator (Hamming kodunun bir üreteç matrisi)
@alg:hamming veri bitlerini 3, 5, 6 ve 7. yerlere koyar. 1000, 0100, 0010 ve 0001 iletilerini bir $G$ matrisinin $1110000$, $1001100$, $0101010$ ve $1101001$ satırları olarak kodlar. 3, 5, 6 ve 7. sütunlarda birim matris vardır, dolayısıyla satırlar bağımsızdır ve boyutu 4 olan kodu gerer. $1011$ iletisi, @fig:lcod-opening ve @ex:hamming-run içindeki gibi, $1110000 + 0101010 + 1101001 = 0110011$ verir.
:::

## Sistematik biçim

Bir kodun, her sıralı taban için bir tane olmak üzere, birçok üreteç matrisi vardır. Satır işlemleri tabanı değiştirir, kodu değiştirmez.

::: theorem thm:lcod-systematic (Sistematik biçim) {lean="none: needs a permutation of the positions that brings an information set to the front; the proof with block matrices is long"}
$C$, $k \ge 1$ olan bir $[n, k]_q$ kodu olsun. $n$ konumun uygun bir permütasyonundan sonra $C$'nin, $A$ bir $k \times (n - k)$ matris olmak üzere, $[\, I_k \mid A \,]$ biçiminde bir üreteç matrisi vardır.
:::

::: proof
$G_0$, $C$'nin bir üreteç matrisi olsun. Satır işlemleri onu [[reduced-echelon-form|indirgenmiş basamak biçimine]] getirir (@thm:rref-exists) ve sonucun satırları yine $C$'nin bir tabanını oluşturur. Rank $k$'dir, dolayısıyla $k$ pivot vardır ve pivot sütunları, sırasıyla, $I_k$'nin sütunlarıdır. Pivot sütunlarını öne taşıyın ve öteki sütunların sırasını koruyun. Matris şimdi $[\, I_k \mid A \,]$'dır ve permütasyon uygulanmış kodu üretir.
:::

$[\, I_k \mid A \,]$ biçimindeki bir üreteç matrisi sistematik biçimdedir. Kod kelimesi $mG = (m, mA)$'dır. İleti ilk $k$ konumda durur, öteki $n - k$ konumda denetimler vardır.

::: algorithm alg:lcod-systematic ($\mathbb{F}_q$ üzerinde sistematik biçim)
Girdi: $\mathbb{F}_q$ üzerinde, rankı $k$ olan $k \times n$ boyutlu bir $G$ matrisi. Çıktı: $[\, I_k \mid A \,]$ ve sütunların $\pi$ permütasyonu; $\pi(j)$, yeni $j$. sütunun eski yeridir. Başlangıçta $\pi$ birim permütasyondur.

1. $i = 1, \dots, k$ için
2. | bir $r \ge i$ satırında sıfırdan farklı bir elemanı olan ilk $j \ge i$ sütununu bulun
3. | $i$ ve $r$ satırlarının yerlerini değiştirin, $i$ ve $j$ sütunlarının yerlerini değiştirin ve bu değişimi $\pi$'ye kaydedin
4. | $i$. satırı, $i$. sütundaki elemanının tersiyle çarpın
5. | her $t \ne i$ satırı için, $i$. satırın, $t$. satırın $i$. sütundaki elemanını yok eden katını $t$. satırdan çıkarın
6. matrisi ve $\pi$'yi döndürün
:::

Rank $k$ olduğunda 2. adım her zaman bir sütun bulur. `examples/D5/linear` içindeki `Systematic` fonksiyonu bu adımları bir $p$ asalı modülünde yapar.

::: example ex:lcod-systematic (Yer değiştirme gerektiren bir kod)
@ex:lcod-hamming-generator örneğindeki matrisin sütunlarını 1, 3, 5, 7, 2, 4, 6 sırasıyla alın. Yeni matris, @fig:lcod-systematic içindeki ilk matristir. İlk üç geçiş 1, 2 ve 3. sütunları temizler. O zaman 4. satırın 4. sütundaki elemanı sıfırdır, bu yüzden algoritma 4. ve 5. sütunların yerlerini değiştirir. Son geçişten sonra $A$'nın satırları 101, 110, 111 ve 011'dir.
:::

::: figure fig:lcod-systematic {fig=d5-lcod-systematic width=1}
$4 \times 7$ ikili bir matris üzerinde @alg:lcod-systematic. Renkli sütunlar bitmiştir. Üç geçişten sonra 4. ve 5. sütunlar (kalın çerçeve) yer değiştirir.
:::

## Bilgi kümeleri

Bir $I$ konum kümesi için $G_I$, $G$'nin indisi $I$'de olan sütunlarının matrisi olsun.

::: definition def:lcod-information-set (Bilgi kümesi)
$C$, üreteç matrisi $G$ olan bir $[n, k]_q$ kodu olsun. $k$ konumdan oluşan bir $I$ kümesine, $G_I$ tersinir olduğunda, $C$'nin bir **bilgi kümesi** (information set) denir.
:::

::: lean def:lcod-information-set
:::

$G$'nin seçimi önemli değildir, çünkü başka bir üreteç matrisi, $B$ tersinir olmak üzere $BG$'dir ve $(BG)_I = B G_I$ olur. $I$ bir bilgi kümesi olduğunda, bir kod kelimesinin $I$'deki harfleri onu belirler: $c_I = m G_I$'den $m = c_I G_I^{-1}$ ve $c = mG$ elde ederiz. Demek ki $I$'deki $k$ harfin her seçimi tek bir kod kelimesine aittir. $G_I$ tersinir olmadığında bir $m \ne 0$ için $m G_I = 0$ olur ve sıfırdan farklı $mG$ kod kelimesi $I$'nin tamamında sıfırdır.

::: example ex:lcod-information-sets (Hamming kodunun bilgi kümeleri)
Veri bitlerinin 3, 5, 6, 7 yerleri bir bilgi kümesi oluşturur. 1, 3, 5, 7 yerleri oluşturmaz: $0101010$ kod kelimesi orada sıfırdır. Dört konumlu 35 kümenin 28'i bilgi kümesidir. Öteki yedisi, ağırlığı 3 olan bir kod kelimesinin sıfır olduğu kümelerdir.
:::

@thm:lcod-systematic gereğince $k \ge 1$ olan her kodun bir bilgi kümesi vardır.

## Denk kodlar

::: definition def:lcod-equivalent (Denk kodlar)
$\mathbb{F}_q$ üzerinde uzunluğu $n$ olan iki $C$ ve $C'$ doğrusal koduna, $C'$, $c \in C$ olmak üzere $(a_1 c_{\pi(1)}, \dots, a_n c_{\pi(n)})$ kelimelerinin kümesi olduğunda **denk kodlar** (equivalent codes) denir. Burada $\pi$, $\{1, \dots, n\}$'nin sabit bir permütasyonudur ve $a_1, \dots, a_n \in \mathbb{F}_q$ sabittir ve sıfırdan farklıdır.
:::

::: lean def:lcod-equivalent
:::

$q = 2$ için skalerlerin hepsi 1'dir, dolayısıyla denklik konumların bir permütasyonudur. Denk kodların $n$, $k$ ve $d$ değerleri aynıdır, her ağırlıktan kod kelimesi sayıları da aynıdır.

::: definition def:lcod-automorphism (Otomorfizma grubu)
$\mathbb{F}_2$ üzerinde uzunluğu $n$ olan bir $C$ kodu alın. $n$ konumun, $C$'yi kendisinin üzerine gönderen permütasyonlarının $\operatorname{Aut}(C)$ grubuna bu **kodun otomorfizma grubu** (automorphism group of a code) denir.
:::

::: lean def:lcod-automorphism
:::

Bir permütasyonu test etmek için $G$'nin satırlarına bakmak yeter, çünkü $C$'nin görüntüsünü permütasyon uygulanmış satırlar gerer ve görüntünün büyüklüğü $C$'ninkiyle aynıdır.

::: algorithm alg:lcod-automorphisms (Aramayla otomorfizmalar)
Girdi: uzunluğu $n$ olan bir ikili kodun bir $G$ üreteç matrisi ve bir $H$ parite denetim matrisi.

1. $n$ konumun her $\pi$ permütasyonu için
2. | $G$'nin her $g$ satırı için, $g'$, bileşenleri $\pi$ ile taşınmış $g$ olsun
3. | bütün satırlar için $H g'^{\mathsf T} = 0$ ise $\pi$'yi yazdırın
:::

::: lean alg:lcod-automorphisms
:::

@sec:lcod-parity kısmının açıkladığı gibi, $H$ matrisi $C$'de olmayı test eder.

::: example ex:lcod-aut-hamming (Hamming kodunun simetrileri)
[7,4] kodu için program $7! = 5040$ permütasyonu dener ve 168 otomorfizma bulur. Grup, uzunluğu 7 olan kodların kümesi üzerinde etki eder ve Hamming koduna denk olan kodlar bu kodun yörüngesidir. Kodun [[stabilizer|sabitleyeni]] onun otomorfizma grubudur. Demek ki @thm:act-orbit-stabilizer gereğince, uzunluğu 7 olan ve ona denk olan $5040/168 = 30$ farklı kod vardır. @ex:lcod-gl3 168 sayısını açıklar.
:::

::: check chk:lcod-generator
1. Uzunluğu 4 olan çift ağırlık kodunun sistematik biçimde bir üreteç matrisini bulun.
2. İki konumlu hangi kümeler $\{0000, 1100, 0011, 1111\}$ kodunun bilgi kümeleridir?
3. $\{000, 110\}$ ve $\{000, 011\}$ kodları denk midir? $\{000, 110\}$ ve $\{000, 111\}$ denk midir?
:::

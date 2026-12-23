---
title: "İş başında Reed-Solomon kodları"
source: content/D5-coding-theory/07-reed-solomon-bch/07-rsb-practice.md
source_hash: "bcc36ee7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizik harflere rastgele isabet etmez. Birçok komşu harfi birden bozar. Harfleri iyi bir sırayla gönderirsek bu bölümün kodları bununla başa çıkar.

## Serpiştirme

::: definition def:rsb-interleaved (Serpiştirilmiş kod)
$C$ bir $[n, k]_q$ kodu ve $I \ge 1$ olsun. $C$'nin $I$ tane kod kelimesini, $c^{(0)}, \dots, c^{(I-1)}$'i, $I \times n$ bir matrisin satırları olarak yazın ve matrisi sütun sütun okuyun. Elde ettiğimiz, uzunluğu $In$ olan kelimelerin oluşturduğu koda, serpiştirme derinliği $I$ ile, $C$ için **serpiştirilmiş kod** (interleaved code) denir.
:::

::: lean def:rsb-interleaved
:::

Demek ki $0 \le i < I$ ve $0 \le j < n$ için, $i$ numaralı kod kelimesinin $j$ harfi $jI + i$ konumuna gider.

::: proposition prop:rsb-interleave (Patlamalar ve serpiştirme) {lean="none: needs the interleaving map on words with its dimension, distance and action on cyclic bursts; the proof is long"}
$C$, $k \ge 1$ olan bir $[n, k, d]_q$ kodu ve $I \ge 1$ olsun. Derinliği $I$ olan serpiştirilmiş kod bir $[In, Ik, d]_q$ kodudur. $1 \le b \le n$ olsun. O zaman uzunluğu en çok $Ib$ olan devirli bir patlama (@def:cycc-burst), $I$ kod kelimesinin her birinde en çok $b$ harfi değiştirir.
:::

::: proof
$I$ kod kelimesi serbesttir ve sıra değiştirme doğrusal ve birebirdir, dolayısıyla boyut $Ik$'dir. Sıfırdan farklı bir kelimenin, ağırlığı en az $d$ olan sıfırdan farklı bir satırı vardır. Bir satırın ağırlığı $d$ ise ve ötekiler 0 ise ağırlık $d$'dir.

$i$ satırının harfleri $p \equiv i \pmod I$ konumlarındadır. Uzunluğu en çok $Ib \le In$ olan devirli bir patlama, $In$ konumlu çemberin ardışık $Ib$ konumunun içindedir. $I$, $In$'yi böldüğü için bunların arasında $I$ modülündeki her sınıf tam olarak $b$ kez geçer.
:::

$C$ için bir çözücü $b$ hatayı düzeltiyorsa, $I$ çözücü birlikte, uzunluğu en çok $Ib$ olan her devirli patlamayı düzeltir. En küçük uzaklık değişmemiştir. Serpiştirme patlamalara karşı işe yarar (@fig:rsb-interleave), rastgele hatalara karşı yaramaz.

::: figure fig:rsb-interleave {fig=d5-rsb-interleave width=1}
Uzunluğu 15 olan kod kelimeleri için 8 derinliğinde serpiştirme. Harfler sütun sütun gönderilir. 8 harflik bir patlama (dolu), 8 kod kelimesinin her birine bir kez isabet eder.
:::

::: algorithm alg:rsb-interleave (Serpiştirme)
1. girdi: uzunluğu $n$ olan $c^{(0)}, \dots, c^{(I-1)}$ kod kelimeleri
2. $j = 0, \dots, n - 1$ ve $i = 0, \dots, I - 1$ için: $w_{jI + i} \leftarrow c^{(i)}_j$
3. çıktı: $w$
:::

::: lean alg:rsb-interleave
:::

## Diskler, basılı kareler ve uzay araçları

İlk örnek kompakt disktir. ECMA-130 standardı CD-ROM'un kodlanışını betimler [@ecma130, Ek C]. 24 baytlık bir çerçeve, $\mathbb{F}_{256}$ üzerinde bir $[28, 24]$ Reed-Solomon kodunun bir kod kelimesine dönüşür. Sonra 28 bayt $0, 4, 8, \dots, 108$ çerçeve geciktirilir, böylece 28 farklı çerçeveye gider. 28 baytlık her yeni çerçeve bir $[32, 28]$ kodunun bir kod kelimesine dönüşür. İki kod da $d = 5$ olan kısaltılmış Reed-Solomon kodlarıdır (@exr:rsb-shorten).

Gecikmeler bir serpiştirmedir. İkinci kodun çözücüsünün ardışık 16 çerçevede vazgeçtiğini ve bunların baytlarını silinmiş diye işaretlediğini varsayın. Birinci kodun bir kelimesinin baytları 4'er çerçeve arayla gelir, dolayısıyla bunların en çok 4'ü bu çerçevelerdedir. Birinci kod 4 silintiyi düzeltir (@prop:chan-erasures).

İkinci örnek basılıdır. Bir karekodun verisini, cisim polinomu @ex:ffc-aes-qr örneğindeki $x^8 + x^4 + x^3 + x^2 + 1$ olmak üzere, $\mathbb{F}_{256}$ üzerindeki Reed-Solomon kodları korur. Kompakt disk aynı polinomu kullanır. Dört düzey vardır. Karekodu geliştiren DENSO WAVE'in sayfası bir örnek verir: 100 veri harfi ile 100 denetim harfi, 50 yanlış harfe izin verir [@denso2026]. Bu, $\lfloor (n - k)/2 \rfloor$ kuralıdır.

Üçüncü örnek uzaydan gelir. Uzay araçlarından telemetri için bir standart, $\mathbb{F}_{256}$ üzerinde, 1, 2, 3, 4, 5 ya da 8 derinliğinde serpiştirilen $[255, 223]$ ve $[255, 239]$ kodlarını içerir [@ccsds2023]. Bunlar bir zincirlemenin dış kodları olabilir. Oradaki iç kod, bir bit akışı üzerinde çalışan ve birkaç bitlik belleği olan bir evrişimli koddur. Çözücüsü hatalarını patlamalar hâlinde yapar ve serpiştirme bunları birkaç kod kelimesine dağıtır. Evrişimli kodlar bu ciltte yoktur.

## Geriye kalan

Kodlayabiliyoruz ve kaç hatanın düzeltilebileceğini biliyoruz. Henüz hızlı bir çözücümüz yok. $q^k$ kod kelimesinin hepsi üzerinde bir arama, bunlardan $256^{223}$ tane varken olanaksızdır. Bölüm 8 bunun yerine doğrusal denklemler çözer, Bölüm 13 ise en küçük uzaklığın yarısının ötesine geçer.

## Eğrilerden daha uzun kodlar {#sec:rsb-link-t4 link=T4}

Bir Reed-Solomon kodunun uzunluğu en çok $q$'dur, çünkü $\mathbb{F}_q$ üzerindeki bir doğrunun yalnızca $q$ noktası vardır. Bir eğrinin daha çok noktası olabilir. Bir eğri üzerindeki fonksiyonların değerlerini alırsak cebirsel geometri kodlarını elde ederiz. Uzaklıkları, @thm:rsb-rs-mds içindeki gibi, böyle bir fonksiyonun sıfırları üzerindeki bir sınırdan gelir. T4, sonlu cisimler üzerindeki eğrilerin noktalarını sayar.

::: check chk:rsb-practice
1. Uzunluğu 15 olan bir kod 3 hatayı düzeltir. Derinliği 10 olan serpiştirilmiş kod hangi uzunlukta patlamaları düzeltebilir ve kodun uzunluğu nedir?
2. @prop:rsb-interleave içinde, uzunluğu $\ell$, $I$'nın bir katı olmayan bir patlama için hangi sınırı elde ederiz?
3. Kompakt diskin $[32, 28]$ kodu kaç yanlış baytı, kaç silinmiş baytı düzeltir?
:::

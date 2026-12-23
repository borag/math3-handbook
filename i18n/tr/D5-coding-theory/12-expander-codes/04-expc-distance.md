---
title: "Genişlemeden uzaklık"
source: content/D5-coding-theory/12-expander-codes/04-expc-distance.md
source_hash: "85f7afb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kod kelimesi, hatalarını hiçbir denetimin görmediği bir kelimedir. Sıfırdan farklı harflerinin konumlarının biricik bir komşusu olsaydı, o denetim sıfırdan farklı tek bir harf görürdü. Bu olamaz.

::: theorem thm:expc-distance (Genişleme uzaklık verir)
$H$, $\mathbb{F}_q$ üzerinde, Tanner çizgesi $\alpha \ge 1/2$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici olan bir matris ve $C = \{x : Hx^{\mathsf T} = 0\}$ olsun. O zaman $C$'nin sıfırdan farklı her kod kelimesinin ağırlığı $\gamma n$'den büyüktür. Demek ki $C \ne \{0\}$ ise $d(C) > \gamma n$'dir.
:::

::: proof
$x \in C$ sıfırdan farklı olsun ve $S$, $x_i \ne 0$ olan konumların kümesi olsun. $|S| \le \gamma n$ olduğunu varsayalım. @thm:expc-unique gereğince $S$ kümesinin, yalnızca bir $i \in S$ konumuna bağlı olan bir $j$ biricik komşusu vardır. $\sum_k h_{jk} x_k = 0$ toplamında yalnızca $h_{ji} x_i$ terimi 0'dan farklıdır. Bu bir çelişkidir. $d(C)$ hakkındaki iddia @thm:lcod-min-weight teoreminden çıkar.
:::

::: lean thm:expc-distance
:::

İspat $H$'nin elemanlarına bakmaz. Ayrıtlarda sıfırdan farklı hangi sayılar bulunursa bulunsun, aynı sınır elde edilir.

::: definition def:expc-expander-code (Genişletici kod)
$G$, $\alpha \ge 1/2$ olan ve denetimlerinin derecesi en çok $d$ olan bir $(c, \gamma, \alpha)$ iki parçalı genişletici olsun. $C(G)$ ikili koduna $G$'nin bir **genişletici kod**u (expander code) denir.
:::

::: lean def:expc-expander-code
:::

$d$ sınırı çözücü için önemlidir: bir denetimdeki işi sınırlar. Uzaklık için bir rolü yoktur.

::: example ex:expc-lines-distance (Noktaların ve doğruların kodu)
@ex:expc-lines örneğindeki çizge, uzunluğu 169 ve boyutu 36 olan, denetimlerinin derecesi 13 olan bir ikili kod verir. @thm:expc-distance gereğince en küçük uzaklığı en az 7'dir. Doğrudan bir argüman daha fazlasını verir. $i$, 1 harfi bulunan bir konum olsun. 11 denetiminin her birinde ikinci bir 1 harfi vardır ve bunlar 11 farklı konumdadır, çünkü iki noktanın en çok bir ortak doğrusu vardır. Demek ki uzaklık en az 12'dir.
:::

## Rastgele çizgelerden iyi kodlar

@thm:expc-random teoreminin rastgele çizgesinde bir denetimin derecesi büyük olabilir. Böyle denetimleri böleriz.

::: proposition prop:expc-good (Genişletici kodlar asimptotik olarak iyidir) {lean="none: rests on thm:expc-random"}
$0 < R < 1$ olsun. Şu özelliği taşıyan bir $\gamma > 0$ ve bir $d$ vardır. Yeterince büyük her $n$ için, $n$ konumlu ve denetimlerinin derecesi en çok $d$ olan bir $G$ $(5, \gamma, 3/4)$ iki parçalı genişleticisi vardır ve $C(G)$'nin oranı en az $R$'dir. Bu kodlar asimptotik olarak iyi bir aile oluşturur.
:::

::: proof
$\beta = (1 - R)/2$ ve $m = \lceil \beta n \rceil$ olsun. $3/4 < 1 - 1/5$ olduğu için @thm:expc-random öyle bir $\gamma$ verir ki, yeterince büyük her $n$ için $m$ denetimli en az bir $G_0$ çizgesi bir $(5, \gamma, 3/4)$ iki parçalı genişleticidir.

$d = \lceil 20/(1 - R) \rceil$ olsun. $G_0$'da derecesi $D \ge 1$ olan her denetimin yerine $\lceil D/d \rceil$ denetim koyun. Onun $D$ ayrıtını bunlar arasında, her birine en çok $d$ ve en az bir ayrıt düşecek biçimde paylaştırın. Derecesi 0 olan denetimleri atın. Yeni çizgeye $G$ deyin. Her konumun yine beş farklı denetimi vardır. $N(S)$'deki bir denetimin yerine gelen denetimlerin en az biri $S$'ye bağlıdır. Demek ki $|N(S)|$ küçülmez ve $G$ de bir $(5, \gamma, 3/4)$ iki parçalı genişleticidir.

$D$ derecelerinin toplamı $5n$'dir ve $\lceil D/d \rceil \le 1 + D/d$'dir. Demek ki $G$'nin denetimlerinin sayısı en çok şudur:
$$ m + \frac{5n}{d} \le \frac{(1 - R)n}{2} + 1 + \frac{(1 - R)n}{4} = \frac{3(1 - R)n}{4} + 1 $$
$n \ge 4/(1 - R)$ için bu en çok $(1 - R)n$'dir. @prop:expc-ldpc-rate gereğince $C(G)$'nin oranı en az $R$'dir. @thm:expc-distance gereğince göreli uzaklık $\gamma$'dan büyüktür.
:::

Oran, 1'in altındaki herhangi bir sayı olabilir, ama o zaman $\gamma$ küçüktür. Bölüm 4'ün Gilbert-Varshamov eğrisi üzerindeki kodlarının uzaklığı çok daha büyüktür. Genişletici kodların başka bir üstünlüğü vardır: çizgeleri bir çözücüye ne yapacağını söyler.

::: check chk:expc-distance
1. Bir Tanner çizgesi, 2000 konumlu bir $(5, 1/100, 3/5)$ iki parçalı genişleticidir. $\alpha \ge 1/2$ gerektiren @thm:expc-distance, bu çizgenin bir $C \ne \{0\}$ kodunun uzaklığı hakkında ne söyler?
2. @prop:expc-good önermesinin ispatı $c = 5$'i nerede kullanır? $c = 4$ yeter miydi?
3. Derecesi 7 olan bir denetim $d = 3$ ile bölünüyor. Kaç yeni denetim vardır ve yeni kod neden eskisinin içindedir?
:::

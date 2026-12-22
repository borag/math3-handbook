---
title: "Bir tablo"
source: content/T2-algebraic-number-theory/06-class-group/01-fcls-opening.md
source_hash: "b4c9fbf8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt{-5}]$'te $6$ sayısının indirgenemez elemanlara iki çarpanlaması vardır: $2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Bölüm 3 bunları ideallerle açıkladı. Dört çarpan $\mathfrak{p}_2$, $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$ asal ideallerine parçalanır ve iki çarpanlama bu asalları iki yolla gruplar. $\operatorname{Cl}(K)$ sınıf grubu, bir halkanın bu tür yeniden gruplamalara ne kadar izin verdiğini ölçer. Mertebesi ancak ve ancak $\mathcal{O}_K$ bir esas ideal bölgesi ise $1$'dir, bu da ancak ve ancak $\mathcal{O}_K$'de tek türlü çarpanlama geçerli ise olur (A7, @prop:dede-class-trivial). $\mathbb{Z}[\sqrt{-5}]$ için mertebe $2$'dir (@prop:dede-class-z-sqrt-5).

Demek ki bu bölümün sorusu şudur: $\operatorname{Cl}(K)$ ne kadar büyüktür? Sonlu mudur ki? Bölüm 3 bunu sanal kuadratik cisimler için yanıtladı. Orada her sınıf, normu en çok $\sqrt{\lvert d_K\rvert/3}$ olan bir ideal içerir (@prop:idfn-class-bound) ve normu sınırlı olan yalnızca sonlu sayıda ideal vardır (@prop:idfn-finite). İspat, düzlemdeki bir kafesin en kısa bir vektörünü kullandı ve $\mathbb{Q}(\sqrt 2)$'ye ya da $\mathbb{Q}(\sqrt[3]{7})$'ye genişlemez.

## Sayılar

Aşağıdaki tablo, $2$'den $47$'ye kadar karesiz $d$ ile $K = \mathbb{Q}(\sqrt{-d})$ ve $K = \mathbb{Q}(\sqrt d)$ kuadratik cisimleri için $\operatorname{Cl}(K)$'nin mertebesini listeler. $-d$ sütunları mertebeleri $\mathbb{Q}(\sqrt{-d})$ için, $+d$ sütunları ise $\mathbb{Q}(\sqrt d)$ için verir. @sec:fcls-finite kısmı bu mertebeye $h_K$ sınıf sayısı adını verir.

| $d$ | $-d$ | $+d$ | $d$ | $-d$ | $+d$ | $d$ | $-d$ | $+d$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $2$ | $1$ | $1$ | $17$ | $4$ | $1$ | $34$ | $4$ | $2$ |
| $3$ | $1$ | $1$ | $19$ | $1$ | $1$ | $35$ | $2$ | $2$ |
| $5$ | $2$ | $1$ | $21$ | $4$ | $1$ | $37$ | $2$ | $1$ |
| $6$ | $2$ | $1$ | $22$ | $2$ | $1$ | $38$ | $6$ | $1$ |
| $7$ | $1$ | $1$ | $23$ | $3$ | $1$ | $39$ | $4$ | $2$ |
| $10$ | $2$ | $2$ | $26$ | $6$ | $2$ | $41$ | $8$ | $1$ |
| $11$ | $1$ | $1$ | $29$ | $6$ | $1$ | $42$ | $4$ | $2$ |
| $13$ | $2$ | $1$ | $30$ | $4$ | $2$ | $43$ | $1$ | $1$ |
| $14$ | $4$ | $1$ | $31$ | $3$ | $1$ | $46$ | $4$ | $1$ |
| $15$ | $2$ | $2$ | $33$ | $4$ | $1$ | $47$ | $5$ | $1$ |

Göz burada pek düzen bulmaz. Sanal tarafta değerler sıçrar: $d = 43$'te $1$, $d = 41$'de $8$ ve $d = 47$'de $5$. Çift sayı olan değerler sıktır, $1$ dışındaki, tek sayı olan değerler ise seyrektir. Gerçek tarafta hemen hemen her değer $1$ ya da $2$'dir. @fig:fcls-opening aynı şeyi $\lvert d \rvert \leq 200$ için gösterir. Oradaki $122$ sanal cisimden $9$'unun sınıf sayısı $1$'dir ve en büyük sınıf sayısı $d = -194$'te $20$'dir. $121$ gerçek cisimden $68$'inin sınıf sayısı $1$'dir ve $3$ ya da $4$'ü yalnızca $d = 79$, $142$ ve şu beş değer verir: $82$, $130$, $145$, $170$, $195$.

Gerçek bir cisim için Bölüm 3'ün sınıf grubunu kullanırız; onda bütün esas idealler tek bir sınıftadır. Bölüm 8'de bir de dar sınıf grubu vardır; orada bir esas idealin normu pozitif olan bir üreteci olmalıdır. Onun mertebesi iki kat büyük olabilir.

## Ne ispatlıyoruz

Tablo iki tür soru doğurur. Birinci türden soruların cevapları bu bölümdedir.

1. Her sayı cisminin sınıf grubu sonlu mudur? Evet (@thm:fcls-finite).
2. Onu nasıl hesaplarız ve cevabın doğru olduğunu nereden biliriz? @sec:fcls-by-hand kısmı bunu elle, @sec:fcls-machine kısmı ise bir matrisle yapar.
3. Sonlulukla ne yapabiliriz? @sec:fcls-equations kısmı onunla denklemler çözer, @sec:fcls-s-integers kısmı ise bütün idealleri esas yapar.

İkinci türden sorular sayıların dağılımı üzerinedir. Hangi sanal cisimlerin sınıf sayısı $1$'dir? Sınıf sayısı $1$ olan sonsuz sayıda gerçek cisim var mıdır? $3$, $h_K$'yi ne sıklıkta böler? Birincinin tam bir cevabı vardır ve bu cevap kolay değildir. İkincisi hâlâ açık bir sorudur. Üçüncüsü için bir sanı vardır ve @exr:fcls-cohen-lenstra alıştırması onu test eder.

::: remark rem:fcls-nine-fields (Sınıf sayısı bir)
Sınıf sayısı $1$ olan sanal kuadratik cisimler, $d = 1, 2, 3, 7, 11, 19, 43, 67, 163$ olan dokuz $\mathbb{Q}(\sqrt{-d})$ cismidir (@thm:qfld-class-number-one). Başka böyle cisim olmadığının ispatı Gauss'tan bir yüzyıldan uzun bir süre sonra geldi ve Bölüm 8 onun hikâyesini anlatır.
:::

Tablodaki her sayı iki kez hesaplandı: @sec:fcls-machine kısmının programıyla idealler kullanılarak ve Bölüm 8'in indirgenmiş formlarıyla. İki hesap, $\lvert d \rvert \leq 200$ olan $243$ cismin hepsinde uyuşur.

::: check chk:fcls-opening
1. $2 \leq d \leq 47$ olan $\mathbb{Q}(\sqrt{-d})$ cisimlerinden her ideali esas olanları tablodan okuyun.
2. $\mathbb{Z}[\sqrt{-6}]$'da $6$'yı iki yolla indirgenemez elemanların bir çarpımı olarak yazın.
3. Tablo $\mathbb{Q}(\sqrt{-26})$ için $6$ verir. Bu sayı $y^2 + 26 = x^3$'ün hangi çözümünü açıklar (@sec:idfn-equations)?
:::

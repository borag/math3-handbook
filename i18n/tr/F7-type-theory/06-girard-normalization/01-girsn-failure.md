---
title: "Tait yöntemi neden başarısız olur"
source: content/F7-type-theory/06-girard-normalization/01-girsn-failure.md
source_hash: "d776fd90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tait yöntemi her $A$ tipi için bir $\mathrm{Red}_A$ kümesini $A$ üzerinde özyineleme ile tanımlar ve $A \to B$ kümesi, daha küçük $A$ ve $B$ tiplerinin kümelerini kullanır. Bu kısımda tanımı $\forall X.A$ için genişletmeyi deniyoruz, bir döngü buluyoruz ve Girard'ın bu döngüyü nasıl aştığını anlatıyoruz.

## İspatın terimleri

@sec:stlc-tait kısmındaki gibi, ispat saf λ-terimleri ve Curry biçimindeki F sistemi (@sec:sysf-rules) ile çalışır. Bir tipleme yargısının terimi saf bir terimdir ve $\forall$ için iki kural onu değiştirmez. SN, güçlü normalleşen saf terimlerin kümesidir ve $M \in \mathrm{SN}$ için $\nu(M)$, $M$'nin en uzun indirgemesinin uzunluğudur. Curry biçimi için elde edilen bir sonuç, silme $|M|$ yoluyla Church biçimi için de bir sonuç verir. Bunu şu lemma gösterir.

::: lemma lem:girsn-erasure (Silme ve güçlü normalleşme)
$M$, Church biçiminde bir F sistemi terimi olsun. $|M|$ güçlü normalleşen ise $M$ de güçlü normalleşendir.
:::

::: proof
$\Lambda(M)$, $M$ içindeki $\Lambda$ sembollerinin sayısı olsun. Bir $\beta\forall$-adımı $(\Lambda X.P)\,[B] \to_\beta P[X := B]$ bir $\Lambda$'yı kaldırır ve yenisini eklemez, çünkü $X$ yerine bir tip koymak hiçbir yere terim koymaz. Bu yüzden $\Lambda(M)$'yi $1$ azaltır ve silinmiş hâli değiştirmez. $M$'nin bir $\beta$-adımı, $|M|$'nin bir $\beta$-adımını verir (@sec:sysf-rules). $M$'nin sonsuz bir indirgemesi olduğunu varsayalım. İki $\beta$-adımı arasında yalnızca sonlu sayıda $\beta\forall$-adımı vardır, çünkü her biri $\Lambda$'yı azaltır. Bu yüzden indirgemede sonsuz sayıda $\beta$-adımı vardır. Bunların silinmiş hâlleri $|M|$'nin sonsuz bir indirgemesini oluşturur ve bu mümkün değildir.
:::

::: lean lem:girsn-erasure
:::

Bu nedenle Curry biçiminde tiplenebilen her terimin SN içinde olduğunu ispatlamak yeterlidir. Bölümün geri kalanında “terim”, saf bir λ-terimi demektir.

## Döngü

$\forall$ için denenecek ilk madde, çok biçimli bir terimi her örnekte indirgenebilir olan bir terim olarak okur:
$$ M \in \mathrm{Red}_{\forall X.A} \quad\text{olması için koşul:}\quad M \in \mathrm{Red}_{A[X := B]} \text{, şu tiplerin her biri için: } B. $$ {#eq:girsn-tait-forall}
Curry biçiminde ${\forall}\mathrm{E}$ kuralı terimi değiştirmez, bu yüzden bu madde $M$'nin bütün $A[X := B]$ tiplerinde indirgenebilir olmasını ister. Bu, tip üzerinde özyineleme ile bir tanım değildir. $A[X := B]$ örneği $\forall X.A$'dan daha büyük olabilir ve $B = \forall X.A$ için $\forall X.A$'nın kendisini içerir. $A = X \to X$ için $\mathrm{Red}_{\forall X.X \to X}$ kümesi, $\mathrm{Red}_{(\forall X.X \to X) \to (\forall X.X \to X)}$ üzerindeki bir koşulla tanımlanırdı. Bu küme ise $\mathrm{Red}_{\forall X.X \to X}$'ten tanımlanır (@fig:girsn-circle). Nedeni @sec:sysf-impredicative kısmındaki impredikatifliktir: niceleyici, tanımlanmakta olan tipi de içeren bir tip sınıfı üzerinde dolaşır.

::: figure fig:girsn-circle {fig=f7-girsn-circle width=1.0}
Tait'in $\forall$ için maddesindeki döngü. Solda, $\mathrm{Red}_{A \to B}$ tanımı daha küçük iki tipin kümelerini kullanır ve oklar aşağı iner. Sağda, $\forall X.X \to X$ kümesi her $B \to B$ örneğinin kümesini kullanırdı. $B = \forall X.X \to X$ örneği ise tanımlanmakta olan kümeyi kullanır, bu yüzden ok geri döner.
:::

## Girard'ın çıkış yolu

@thm:stlc-tait ispatı, $\mathrm{Red}_A$ kümelerinin yalnızca üç özelliğini kullanır: @prop:stlc-reducible-sn içindeki CR1, CR2 ve CR3. Girard bu özelliklere sahip her terim kümesine indirgenebilirlik adayı adını verdi ve $\forall X$'in tipler yerine adaylar üzerinde dolaşmasını sağladı [@girard1971]. Bu durumda $\forall X.A$ kümesi, bütün $R$ adayları üzerinden, $X$ yerine $R$ okunarak elde edilen $A$ kümelerinin kesişimidir. Bu tanım $A$ üzerinde özyinelemelidir: sağ taraf $A[X := B]$'yi değil, $A$'yı kullanır. Adaylar tip değil kümedir, bu yüzden tanım, tanımlanmakta olan kümeye bağlı değildir. Döngü adayların içine taşınmıştır: $\forall X.A$ kümesi kendisi bir adaydır, dolayısıyla kendi kesişiminin alındığı kümelerden biridir. Bu, tanım için zararsızdır; çünkü tanım, küme teorisindeki bir tanımın yapabileceği gibi, bir özelliğe sahip bütün terim kümeleri üzerinden niceleme yapar. İspatın gücü için ise zararsız değildir ve @sec:girsn-consistency kısmı buna geri döner.

İspat o zaman @fig:girsn-opening içindeki plana sahip olur. Adaylar ok altında ve kesişimler altında kapalıdır (@sec:girsn-candidates). Her serbest tip değişkeni için bir adayla birlikte bir tip, bir aday olarak okunur ve tiplerde yerine koyma bu okumayla uyuşur (@sec:girsn-interpretation). Tiplenebilen her terim, tipinin okumasının içindedir ve bu yüzden SN içindedir (@sec:girsn-girard).

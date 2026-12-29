---
title: "Bir teoriler tablosu ve anlamı"
source: content/F13-proof-theory/12-beyond-predicativity/08-impd-table.md
source_hash: "26bab219"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cildin teorilerini ve onların üstündeki bazılarını tek bir tabloya koyuyoruz. Sonra bilinen kısmın nerede bittiğini ve böyle bir tablonun bize ne anlattığını soruyoruz.

## Tablo

| Ordinal | Teoriler | Kaynak |
| --- | --- | --- |
| $\omega^\omega$ | $\mathsf{RCA}_0$, $\mathsf{WKL}_0$ | derleme makalesi, Teorem 5.10 |
| $\varepsilon_0$ | $\mathsf{PA}$, $\mathsf{ACA}_0$ | @cor:gent-ordinal-of-pa, @cor:soar-aca-ordinal |
| $\Gamma_0$ | $\mathsf{ATR}_0$; evrenli ve W-tipsiz tip teorisi | derleme makalesi, Teorem 5.10; Rathjen, Teorem 7.1 |
| $\psi(\varepsilon_{\Omega + 1})$ | $\mathsf{ID}_1$; parametresiz $\Pi^1_1\text{-}\mathsf{CA}_0$ | @thm:impd-upper; Freund, Kısım 7 |
| $\psi_0(\Omega_\omega)$ | $\Pi^1_1\text{-}\mathsf{CA}_0$, $\mathsf{ID}_{< \omega}$ | derleme makalesi, Teorem 5.13 |
| $\psi_0(\varepsilon_{\Omega_\omega + 1})$ | $\Pi^1_1\text{-}\mathsf{CA} + \mathsf{BI}$ | derleme makalesi, Teorem 5.13 |
| $\psi_0(\varepsilon_{\mathrm{I} + 1})$ | $\Delta^1_2\text{-}\mathsf{CA} + \mathsf{BI}$; tek evrenli ve W-tipli tip teorisi | derleme makalesi, Teorem 5.14; Rathjen, Teorem 5.2 |

Derleme makalesi için [@rathjensieg2024], Rathjen'in metni için [@rathjen2017], Freund'un metni için [@freund2022] kaynağına bakın. Bu kitap $\varepsilon_0$ için iki sınırı da, $\mathsf{ID}_1$ için ise alt sınırı ispatlar (@thm:impd-lower). Öbür bütün sınırlar kaynaklardan gelir ve burada ispatlanmaz. @fig:impd-table sıralamayı gösterir.

::: figure fig:impd-table {fig=f13-impd-table width=0.95}
Tablonun ordinalleri, aşağıdan yukarıya. Her çubukta teorileri vardır. Ölçek doğru değildir: Sonlu sayıda toplam ve $\omega$'nın kuvveti hiçbir zaman tablonun bir ordinalinden sıradakine götürmez.
:::

$\mathsf{PRA}$'da $X$ küme değişkeni yoktur (@def:gent-pax), dolayısıyla tabloda değildir. @cor:soar-friedman gereğince $\mathsf{WKL}_0$, $\mathsf{PRA}$'dan daha çok $\Pi_2$ cümlesi ispatlamaz. $0$ indisi olmayan bir teoride, dilinin bütün formülleri için tümevarım vardır. $\mathsf{BI}$, bütün formüller için, her iyi sıralama boyunca sonlu ötesi tümevarımdır. $\Delta^1_2\text{-}\mathsf{CA}$ ise başında hem $\forall Z_1 \exists Z_2$ hem $\exists Z_1 \forall Z_2$ ile yazılabilen formüller için kavramadır. $\mathrm{I}$ harfi, $\xi \mapsto \Omega_\xi$ altında kapalı olan daha da büyük bir işareti temsil eder.

Tip teorileri Martin-Löf'ünkilerdir ve Rathjen onları kümeler teorileriyle ve ikinci mertebeden aritmetikle karşılaştırır. W-tipleri olmadan, sonsuz sayıda evren bile yalnızca $\Gamma_0$'a götürür. Univalence aksiyomu bunu değiştirmez [@rathjen2017, Sonuç 7.2]. Bir W-tipi (@def:indt-w-type), iyi temelli ağaçların tümevarımsal bir tanımıdır. W-tipli tek bir evrenin gücü $\Delta^1_2\text{-}\mathsf{CA} + \mathsf{BI}$'ninkiyle aynıdır ve ikisi aynı $\Pi_2$ cümlelerini ispatlar. Demek ki büyük farkı evrenler değil, tümevarımsal tanımlar yapar.

## Bilinen kısmın bittiği yer

Bütün $\Pi^1_2$ formülleriyle kavrama için Rathjen'in ordinal çözümlemeleri vardır ve Arai, $\Delta^1_2\text{-}\mathsf{CA}$'nın üstündeki teorilere başka yollar bulmuştur [@rathjensieg2024, Ek D.2]. Oradaki ordinallerin adları birçok yeni kural gerektirir. Bütün formüller için kavraması olan tam ikinci mertebeden aritmetik için derleme makalesi şöyle der: “Tam ikinci mertebeden aritmetiğin bir ordinal çözümlemesini verme amacına henüz ulaşılmamıştır” [@rathjensieg2024, Kısım 5.3.2]. Bu, Şubat 2024 düzeltmesinin metnidir.

Daha yeni iddialar vardır. T. Arai, sabit her $N$ için, $\Pi_N$ formülleri için koleksiyonu olan bir kümeler teorisinin ordinal çözümlemesini verir [@arai2023]. Teorem 1.4'ünde bütün $N$'ler üzerinden limiti alır ve tam ikinci mertebeden aritmetiğin bir ordinalini ifade eder. H. Towsner, ikinci mertebeden aritmetiğin tamamının bir çözümlemesini duyurur [@towsner2024]. Metin, üzerinde çalışılan bir metin olarak işaretlenmiştir ve sınırları henüz hesaplamaz. İkinci bir metin, parametresiz $\Pi^1_2$ formülleri için kavramaya yakın bir parçayı ele alır [@towsner2025]. 28 Aralık 2026'da bu üçü ön baskıdır ve hakem denetiminden geçmiş bir biçimlerini bulamadık. Bu kitabın hiçbir sonucu onlara dayanmaz.

## Bir ordinalin anlattığı

Bir $T$ teorisinin ordinal çözümlemesi genellikle bir sayıdan fazlasını verir. Bunun bütün parçalarını $\mathsf{PA}$ için gördük.

- *Tutarlılık.* Sonlu yöntemlerin ötesine geçen tek bir ilke yeter: Azalan belirli bir ad dizisi bitmelidir (@thm:gent-consistency).
- *Fonksiyonlar.* $T$'nin hangi programların tam olduğunu ispatladığı söylenebilir. $\mathsf{PA}$ için bunlar, $\alpha < \varepsilon_0$ olan bir $F_\alpha$'nın altındaki fonksiyonlardır (@thm:ptot-classification).
- *Sınırlar.* Ordinal, $T$'nin ispatlamadığı doğru bir ifadeye iki yol verir. Böyle bir ifade, $T$'de ispatlanabilir biçimde, $T$'nin ordinalinin iyi sıralı olduğunu gerektirebilir; Kruskal teoremi ve boşluklu teorem böyledir. Ya da $T$'nin tam olduğunu ispatlayamadığı bir program verebilir; Herkül oyunu böyledir.

Neyi *anlatmaz*? Bir teoriyi kesin kılmaz. $\varepsilon_0$'ın iyi sıralı olduğu da bir iddiadır ve $\mathsf{PA}$'dan kuşku duyan biri bu iddiadan da kuşku duyabilir. Kazanç, bütün ispatlar hakkındaki bir sorunun tek bir somut sıralama hakkındaki bir soruya dönüşmesidir. $\Omega$ içeren adlar için bunu görmek daha zordur: Bu adların iyi sıralı olduğuna verdiğimiz ispat, sayılamaz bir küme kullanır (@thm:impd-notation).

Ayrıca ordinal teoriyi belirlemez. Aritmetiğin bütün doğru cümleleri yeni aksiyom olarak eklenmiş $\mathsf{PA}$'nın ordinali yine $\varepsilon_0$'dır (@sec:gent-boundedness). Bu teori çok daha fazla programın tam olduğunu ispatlar. $\mathsf{RCA}_0$ ile $\mathsf{WKL}_0$'ın ordinali aynıdır, ama Heine-Borel teoremini yalnızca biri ispatlar. Demek ki tablo teorileri büyüklüklerine göre değil, tek bir ölçüye göre sıralar. Kümeler teorisinin olağan aksiyomlarının da çok altında biter.

::: check chk:impd-table

1. Evrenli ve W-tipsiz tip teorisi ile tek evrenli ve W-tipli tip teorisi arasında hangi satırlar vardır?
2. Bu kitap tablonun hangi satırlarını iki sınırıyla birlikte eksiksiz ispatlar?
3. $\mathrm{Con}_{\mathsf{PA}}$ cümlesi eklenirse, yeni teori daha çok şey ispatladığı halde, $\mathsf{PA}$'nın ordinali neden aynı kalır?
:::

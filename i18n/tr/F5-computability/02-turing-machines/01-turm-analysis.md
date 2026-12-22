---
title: Turing'in çözümlemesi
source: content/F5-computability/02-turing-machines/01-turm-analysis.md
source_hash: "d12d77df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Turing bir makineden yola çıkmadı. Kâğıt ve kalemle sabit bir kurala göre hesap yapan bir insandan yola çıktı ve bu işin hangi parçalarının temel olduğunu sordu. Bu kısım onun akıl yürütmesini adım adım izler. Her adım, bir kuralın kullanamayacağı bir serbestliği ortadan kaldırır ve sonunda geriye @sec:turm-machine kısmındaki makine kalır.

## Hesap yapan bir insan

1936'da “bilgisayar” sözcüğü hesap yapan bir insan demekti. Turing, sabit bir yöntemi uygulayan böyle bir insanı ele aldı: örneğin uzun bölmeyi ya da bir biçimsel sistemde bir türetim aramayı [@turing1937, Kısım 9]. İnsan kâğıda simgeler yazar, onlara bakar ve sonra ne yazacağına karar verir. Hiçbir şey sezgiye bırakılmaz: her an kural ve kâğıt bir sonraki eylemi belirler. Bu, @sec:rgm-algorithms kısmındaki şu koşuldur: her adım, komutlar ve o andaki veri tarafından belirlenmelidir.

Kâğıt, bir çocuğun aritmetik defteri gibi karelere bölünmüştür ve her karede bir simge bulunur. Turing sonra, hesap yapan her insan için geçerli olan beş kısıtlama öne sürdü.

1. *Sonlu sayıda simge.* Bir insan yalnızca sonlu sayıda simgeyi birbirinden ayırabilir. Sonsuz sayıda simge olsaydı, bazıları birbirinden istenildiği kadar az farklı olurdu ve insan bir karede hangisinin durduğundan emin olamazdı. $17\,325$ gibi uzun bir sayı tek bir simge değildir: insan onu basamak basamak okur.
2. *Sonlu sayıda zihin durumu.* İnsanın bundan sonra yapacağı şey, gördüğüne ve zihin durumuna bağlıdır. Zihin durumu, yöntemin hangi adımında olduğunu ve neleri fark ettiğini kaydeder. Turing, simgelerde olduğu gibi aynı nedenle yalnızca sonlu sayıda zihin durumunun hesaba katılmasının yeteceğini ileri sürdü. İnsanın hatırlaması gereken başka her şey kâğıda yazılabilir.
3. *Sınırlı bir görüş.* İnsan bir anda yalnızca sınırlı sayıda kareyi gözlemler. Daha fazlasını okumak için yer değiştirmesi gerekir.
4. *Her seferinde bir değişiklik.* Bir eylem, gözlenen karelerden birindeki simgeyi değiştirir ya da dikkati başka karelere kaydırır. Daha büyük bir değişiklik, bu tür eylemlerin bir dizisidir.
5. *Sınırlı yer değiştirmeler.* Dikkatin bir yer değiştirmesi, onu daha önce gözlenmiş bir kareye sınırlı bir uzaklıktaki bir kareye götürür. “Yıldızla işaretlenmiş yeri bulan” bir insan, yıldız için kare kare yapılan bir aramayla modellenebilir.

## İnsandan makineye

Bu beş kısıtlama, sonlu sayıda simgeyi ve sonlu sayıda durumu olan, her adımda sınırlı bir bölgeyi okuyup onu az miktarda değiştiren bir süreç bırakır. Turing bunu, hesaplayabildiği hiçbir şeyi kaybetmeden daha da basitleştirdi.

Sınırlı sayıda kareyi görmek, tek bir kareyi görmekle değiştirilebilir. $k$ kareyi okumak, onları tek tek okuyup okunanı durumda hatırlamakla aynıdır. Böyle hatırlamalar sonlu sayıdadır, bu yüzden sonlu sayıda durum yine yeter. Sınırlı uzaklıkta bir yer değiştirme, bir karelik yer değiştirmelerin sınırlı sayıda tekrarıdır. İki boyutlu bir kâğıt, tek sıra kareyle değiştirilebilir. Bir kâğıt, satırlarının listesidir ve satırlar arada bir işaretle art arda yazılabilir. Sıranın sonu olmamalıdır, çünkü kâğıdın sınırı önceden belirlenmez.

Geriye, sonlu bir durum kümesi olan ve bir sıra karelerden oluşan bir şeridi bulunan, bir kare üzerinde bir kafası olan bir makine kalır. Makine her adımda kafanın altındaki simgeyi okur, oraya bir simge yazar, kafayı bir kare sola ya da sağa kaydırır ve yeni bir duruma geçer. Bunların hepsi sonlu bir tabloyla belirlenir. @fig:turm-machine bunu çiziyor. Aynı yıl Post, bir sıra kutu boyunca ilerleyip kutuları işaretleyen ya da silen bir işçiyi anlattı. Bu, Turing'inkine yakın bir modeldir [@post1936].

::: figure fig:turm-machine {fig=f5-turm-machine width=0.9}
Bir Turing makinesi. Şerit, iki yönde de sonu olmayan bir sıra hücredir. Sonlu sayıda hücre dışında hepsi boşluğu tutar, burada boş bırakılmıştır. Kafa çerçeveli bir hücrenin üzerindedir. Sonlu denetim durumu ve geçiş tablosunu tutar. Bir adımda kafanın altındaki simgeyi okur, bir simge yazar, kafayı bir hücre kaydırır ve durumu değiştirir.
:::

## Akıl yürütmenin gösterdiği

Turing'in akıl yürütmesi bir teorem değildir. Öncülü, yani kurala göre hesap yapan bir insan, matematiksel bir nesne değildir ve hiçbir ispat gayriresmî bir kavramı biçimsel bir kavrama bağlayamaz. Akıl yürütmenin yaptığı şey, kısıtlamaları görünür kılmaktır. Makinenin hesaplanabilen her şeyi hesapladığından kuşku duyan biri, çözümlemenin hangi adımının bir hesaplama yöntemi için bozulduğunu göstermelidir. Daha önceki tanımlardan kuşku duyan Gödel bu tanımı kabul etti.

Turing makinesinin hesapladığı fonksiyonların tam olarak bir algoritmanın hesapladığı fonksiyonlar olduğu iddiası Church-Turing tezidir. Bölüm 4 onu ifade eder ve onu destekleyen bulguları toplar. En güçlü bulgu, bugüne kadar önerilen her kesin algoritma tanımının aynı fonksiyonları vermesidir. Bu bölüm bu uyumun ilk durumunu ispatlar: Turing makineleri ve yazmaç makineleri aynı kısmi fonksiyonları hesaplar (@thm:turm-equivalence).

::: check chk:turm-analysis
1. Bir insan, $20$ basamaklı iki sayıyı okul yöntemiyle topluyor. Yöntem en az hangi zihin durumlarına ihtiyaç duyar? Hatırlanmak yerine nelerin yazılması gerekir?
2. Turing'in akıl yürütmesine göre bir insan neden sonsuz sayıda simge kullanamaz? $20$ basamaklı bir sayı yazımı neden tek bir simge değildir?
3. Bir yöntem, insandan uzun bir kelimenin ilk ve son simgesini karşılaştırmasını istiyor. Sınırlı görüşü olan bir insan bu adımı nasıl yapar?
:::

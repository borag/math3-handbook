---
title: "Notlar"
source: content/N11-elliptic-equations/08-eigenvalue-problems/notes.md
source_hash: "433885e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rayleigh 1877'de en pes tonun bir minimum olduğunu ve daha çok kütlenin ya da daha az sertliğin onu düşürdüğünü biliyordu [@rayleigh1877]. Aynı alana sahip bütün zarlar arasında en pes tonun diskinki olduğunu da tahmin etti. Courant 1920'de bütün özdeğerler için min-max formülünü verdi [@courant1920]. 1923 tarihli, dört sayfalık bir makalede @thm:eei-courant teoremini ispatladı [@courant1923]. Hilbert ile yazdığı kitap iki sonucu da tanıttı [@couranthilbert1962]. Faber ve Krahn, Rayleigh'nin tahminini birbirinden bağımsız olarak ispatladılar [@faber1923; @krahn1925].

Perron, pozitif elemanlı bir matrisin pozitif özvektörünü 1907'de buldu [@perron1907]. Krein ve Rutman onun teoremini 1948'de, bir Banach uzayındaki bir koniyi koruyan kompakt operatörlere genişletti [@kreinrutman1948]. @thm:eei-principal teoreminin 1. maddesinin ispatı bu fikri Schauder sabit nokta teoremiyle izler. Berestycki, Nirenberg ve Varadhan 1994'te @eq:eei-min-max formülünü tanım olarak aldılar. Bu yolla keyfî bir sınırı olan sınırlı bölgelere ulaştılar [@berestycki1994].

Pohozaev özdeşliğini 1965'te yayımladı [@pohozaev1965]. Allen ve Cahn 1979'da @eq:eei-allen-cahn denklemini alaşımlardaki tabakalar için kullandılar [@allencahn1979]. De Giorgi'nin sorusu aynı dönemdendir [@degiorgi1979]. Arkasında geometrik bir olgu durur: ölçeklenmiş denklemin tabakaları minimal yüzeylere yakınsar ve $\mathbb{R}^{n-1}$'in tümü üzerindeki bir minimal grafik, $n \le 8$ için bir hiperdüzlemdir. @sec:eei-stable kısmındaki ispat Ghoussoub ve Gui'ninkine yakındır [@ghoussoubgui1998]. $4 \le n \le 8$ için, Aralık 2026 itibarıyla, ek bir koşul olmadan verilmiş hakemli bir ispat bilmiyoruz. OpenAI'ın 26 Eylül 2026 tarihli bir ön baskısı $n = 8$ için bir ispat verdiğini öne sürüyor [@openai2026ad]. Bu, daha küçük $n$'leri de içerirdi: $\mathbb{R}^n$'deki bir çözüm, $\mathbb{R}^8$'de de eklenen değişkenlere bağlı olmayan bir çözümdür. Yine aynı yönde artar ve düzey kümeleri $\mathbb{R}^8$'de hiperdüzlemler ise $\mathbb{R}^n$'de de hiperdüzlemlerdir. Bu bölüm ön baskıyı kullanmaz.

## Buradan nereye

Bölüm 9 pürüzsüz katsayıları bırakır. @thm:eei-spectrum teoreminin özfonksiyonlarının her sınırlı $A$ matrisi için Hölder sürekli olduğunu gösterir. Bölüm 12 sistemlere bakar; orada maksimum ilkesi ve onunla birlikte @sec:eei-principal kısmının karşılaştırmaları bozulur.

N12 sürekli spektrumlu operatörleri ve ikinci terimiyle Weyl yasasını inceler. N20, Faber ve Krahn'ın eşitsizliğini yeniden düzenlemelerle ispatlar. $p = 2^*$ durumunun kendine ait uzun bir hikâyesi vardır, çünkü o, sabit eğrilikli bir metriğin denklemidir.

## Başka kitaplar

[@evans2010, Kısım 6.5, 8.4 ve 9.4] simetrik operatörlerin özdeğerlerini, esas özdeğeri, kısıtlı minimumları ve Pohozaev özdeşliğini içerir. [@gilbargtrudinger2001, Kısım 8.12] sınırlı katsayılı simetrik operatörleri ele alır. [@couranthilbert1962] örnekler ve düğüm çizgileri için hâlâ iyi bir kaynaktır.

Mathlib'de kompakt öz-eşlenik operatörler için spektral teorem vardır [@mathlib2026]. Yazım sırasında orada ne bir açık küme üzerinde Laplasyenin özdeğerlerini ne de pozitif matrisler için bir Perron teoremini bulduk. $2 \times 2$ bir matrisin durumu kısadır ve @exr:eei-lean-perron onu ister.

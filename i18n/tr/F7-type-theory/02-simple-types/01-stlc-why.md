---
title: Neden tipler
source: content/F7-type-theory/02-simple-types/01-stlc-why.md
source_hash: "8542db5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, tipsiz hesap bir mantık olarak okunduğunda neyin yanlış gittiğini ve her terimdeki bir tipin bunu nasıl durdurduğunu anlatır. Kısım, F4'ün tip denetleyicisini üç kural olarak okuyarak biter.

## Kendine uygulama

Bölüm 1'de her terim her terime uygulanabilir. Bir terim kendisine de uygulanabilir, $\lambda x.x x$ terimindeki gibi. Bu, kendisine tek adımda indirgenen ve bu yüzden normal biçimi olmayan $\Omega = (\lambda x.x x)(\lambda x.x x)$ terimini verir (@prop:ulc-omega). Aynı zamanda her $F$ terimi için $Y F =_\beta F(Y F)$ olan $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ sabit nokta kombinatörünü de verir. Bölüm 1'in sonundaki Bağlantı kısmı fonksiyonları özyinelemeyle tanımlamak için $Y$'yi kullandı ve böylece tipsiz hesap her hesaplanabilir fonksiyonu hesaplar. Bunun bedeli, bazı terimlerin normal biçiminin olmamasıdır ve hangilerinin olmadığına karar veren bir algoritma yoktur.

Bir mantık için bedel daha yüksektir. Church 1932 tarihli sistemini λ-hesabı üzerine kurdu [@church1932]: bir formül bir terimdi ve terimlerin çevrimi ispat kurallarından biriydi. $Y$ ile her $F$ terimi için $X =_\beta F X$ olan bir $X = Y F$ sabit noktası vardır. $F$ yerine değilleme terimini alın. O zaman $X$, kendi değillemesine çevrilebilen bir formüldür, tıpkı “bu cümle yanlıştır” cümlesi gibi. Değilleme için olağan kurallarla bu bir çelişki verir. Church bu argümandan kaçmak için değilleme kurallarını kısıtladı, ama Kleene ve Rosser 1935'te daha uzun bir argümanla onun sisteminden bir çelişki türetti [@kleenerosser1935]. Curry 1942'de değilleme gerektirmeyen daha kısa bir argüman buldu [@curry1942]. Herhangi bir $A$ formülü için $F = \lambda x.(x \to A)$ alınırsa $X$ sabit noktası $X \to A$ ile çevrilebilir olur ve koşullu önerme kuralları tek başına $A$'nın bir ispatını verir. Bu argümanların her birinde bir terim, $Y$ aracılığıyla kendisine uygulanır.

## Çare

Church'ün 1940 tarihli cevabı basit tip teorisiydi [@church1940]. Her terim bir tip alır ve $A \to B$ tipindeki bir $M$ terimi yalnızca $A$ tipindeki bir $N$ terimine uygulanabilir. O zaman $M N$ terimi $B$ tipindedir. Bu durumda $x x$ terimine izin verilmez. $x$'in tipi $A$ ise, birinci $x$'in $A' \to B$ biçiminde bir tipi olmalı ve ikinci $x$ de $A'$ tipinde olmalıdır. Böylece $A = A' \to B$ ve $A' = A$ olur, bu da $A = A \to B$ demektir. Bir tip sonlu bir ağaçtır ve $A$ ağacı $A \to B$ ağacının öz parçasıdır, bu yüzden ikisi hiçbir zaman eşit olmaz. Dolayısıyla $\lambda x.x x$, $\Omega$ ve $Y$ terimlerinin tipi yoktur ve yukarıdaki paradoksların ispatları yazılamaz.

Hesap, her hesaplanabilir fonksiyonu hesaplama gücünü kaybeder, karşılığında bir teorem kazanır: tipli bir terimin her indirgemesi durur. Bu, @sec:stlc-tait kısmındaki güçlü normalleşme teoremidir ve tipli hesapların mantık olarak kullanılabilmesinin nedenidir. Bölüm 3 tipli bir terimi bir ispat, bir indirgemeyi de ispattan bir dolambacın kaldırılması olarak okur. O zaman normalleşme, her ispatın doğrudan bir biçime getirilebileceğini söyler ve yanlış bir formülün doğrudan ispatı yoktur.

Kombinatörlerle çalışan Curry, 1934'te kombinatörlerine tip vermişti [@curry1934]. Onun tipleri tipsiz terimlere atanıyordu ve bir terimin birçok tipi olabiliyordu: $\lambda x.x$ birim fonksiyonu her $A$ tipi için $A \to A$ tipindedir. Church her bağlı değişkenin tipini terimin içine, $\lambda x{:}A.x$ gibi yazdı ve böylece onun her teriminin en çok bir tipi vardır. İki biçim, @sec:stlc-rules kısmının iki yarısıdır.

## Kural olarak tip denetimi

F4'ün @alg:typ-type-check algoritması, `fun (x : A) => b` ve uygulamayla yazılmış bir Lean teriminin tipini, serbest değişkenlerin tiplerini veren bir bağlamda bulur. Üç durumu vardır. Bir değişken tipini bağlamdan alır. `fun (x : A) => b` terimi, bağlama $x : A$ eklendiğinde $b$'nin tipi $B$ ise $A \to B$ tipindedir. Bir $f\,u$ uygulaması, $f$'nin tipi $A \to B$ ve $u$'nun tipi $A$ ise $B$ tipindedir. Her durum, “terim bu bağlamda bu tiptedir” önermesinin terimin parçaları hakkındaki önermelerden ne zaman çıktığını söyler. Önermeler çizginin üstünde, sonuç altında olacak biçimde çıkarım kuralları olarak yazılırsa, üç durum F2'nin formüller için kullandığı türden küçük bir doğal çıkarım sistemidir. Türetimleri, @fig:stlc-opening içinde görüldüğü gibi ağaçlardır ve teoremleri bu ağaçlar üzerinde tümevarımla ispatlanır. @sec:stlc-rules kuralları yazar.

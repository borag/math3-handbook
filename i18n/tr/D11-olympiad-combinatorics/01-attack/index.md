---
title: Bir probleme nasıl saldırılır
source: content/D11-olympiad-combinatorics/01-attack/index.md
source_hash: "626e76f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çemberin üzerine altı nokta koyun ve her nokta çiftini bir kirişle birleştirin. Kirişler daireyi kaç bölgeye ayırır? @fig:atk-opening ilk altı durumu gösteriyor. Bir nokta ile bir bölge vardır, sonra 2, 4, 8 ve 16 gelir. Bu beş sayıya bakan herkes sıradaki sayının 32 olmasını bekler. Altıncı çemberde 31 bölge vardır.

::: figure fig:atk-opening {fig=d11-atk-opening}
Bir çember üzerindeki $n$ nokta arasındaki kirişler, $n = 1, 2, \dots, 6$ için; içeride hiçbir üç kiriş aynı noktadan geçmez. Sayılar dört kez ikiye katlanır, sonra katlanma durur: altı nokta 32 değil, 31 bölge verir.
:::

Bu bölüm, hemen çözemediğiniz bir problemle ne yapacağınızı anlatır; olimpiyatta olağan durum da budur. Bir tarif yoktur ama işe yarayan alışkanlıklar vardır ve bölüm bunları gerçek problemler üzerinde iş başında gösterir. Kısım 1 bir problemi yavaş yavaş okur. Kısım 2 tablolar yapar, tahminler yürütür ve çemberle bir örüntünün bozulabileceğini gösterir. Kısım 3 tahminleri ispata çevirir; bunların arasında 2011 Uluslararası Matematik Olimpiyatı'nın terazi problemi de vardır. Kısım 4 ve 5 problemi değiştirir: geriye doğru çalışın, tümleyeni sayın, problemi başka bir dile çevirin ya da daha genel bir soru sorun. Kısım 6 yazılı çözümü anlatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemi okuyup neyin verildiğini, neyin istendiğini ve cevabın hangi biçimde olduğunu söylemek;
- küçük durumları hesaplamak, onları bir tabloya koymak ve tablodan bir tahmin yürütmek;
- bir tahmine güvenmeden önce onu denemek ve birkaç durumun bir örüntüyü asla ispatlamadığını bilmek;
- bir tahmini, tümevarımla ya da problemin yapısında bulunan bir indirgeme bağıntısıyla ispata çevirmek;
- bir problemi değiştirmek: geriye doğru çalışmak, tümleyeni saymak, problemi çevirmek, bir koşul eklemek ya da çıkarmak;
- zayıf önerme tümevarıma direndiğinde daha güçlü bir önermeyi ispatlamak;
- cevabı veren, onun işe yaradığını gösteren ve başka hiçbir şeyin işe yaramadığını gösteren eksiksiz bir çözüm yazmak.

## Ön koşullar

F1 Bölüm 7'deki [[proof-by-induction|tümevarımla ispat]] ve [[strong-induction|güçlü tümevarım]] yöntemlerini, [[base-case|başlangıç adımı]] ve [[induction-hypothesis|tümevarım hipotezi]] ile birlikte, ayrıca F1 Bölüm 3'teki [[proof-by-contradiction|çelişkiyle ispat]] yöntemini bilmeniz gerekir. F1 Bölüm 7'deki [[binomial-coefficient|binom katsayıları]] ve [[fibonacci-number|Fibonacci sayıları]], D1 Bölüm 2'deki sayma ve D1 Bölüm 6'daki indirgeme bağıntıları gerekir. D1 Bölüm 9'dan çizge dilini bilmelisiniz: köşeler, ayrıtlar ve bir köşenin [[vertex-degree|derecesi]]. Kısım 2, bir sayının ikili biçimini, yani F1 Bölüm 8'deki [[base-representation|2 tabanında gösterimi]] kullanır. Bir alıştırma bölgeleri Euler formülüyle, yani D1 Bölüm 13'teki @thm:euler-formula ile sayar.

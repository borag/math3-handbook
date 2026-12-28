---
title: Hazır mısınız?
source: content/F14-monoidal-categories/00-front/02-f14-are-you-ready.md
source_hash: "d9cfd9a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın F6 Kategori Teorisi, A8 Sonlu Grupların Temsilleri, A6 Modüller, A2 İleri Doğrusal Cebir ve A3 Gruplar'dan kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve bilgisayarsız çözün. Çoğu kişi için yaklaşık 60 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:f14-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 1, 2, 4, 5 ve 7. sorular Bölüm 1 için, 15. soru Bölüm 5 için gereklidir. 13 ve 14. sorular Bölüm 6 için, 3. soru Bölüm 7 için gereklidir. 6 ve 12. sorular Bölüm 8 için gereklidir. 8'den 10'a kadar olan sorular Bölüm 9 için, 11. soru Bölüm 12 için gereklidir.

## Kategoriler

1. Bir $G$ grubu, bir nesnesi olan bir $\mathsf{B}G$ kategorisidir. $\mathsf{B}G$'den, bir $K$ cismi üzerindeki vektör uzaylarının kategorisine giden bir funktör nedir? Böyle iki funktör arasında bir doğal dönüşüm nedir? Ne zaman bir izomorfizmadır?
2. Her $A$ Abel grubu için $\eta_A \colon A \to A$ bir homomorfizma olsun ve bu aile $A$'ya göre doğal olsun. Bütün $A$'lar ve bütün $x \in A$ için $\eta_A(x) = n x$ olacak biçimde bir $n$ tam sayısı olduğunu gösterin.
3. $X$, 2 elemanlı, $Y$ de 3 elemanlı bir küme olsun. Kümeler üzerinde $\operatorname{Hom}(X, -)$ funktöründen $\operatorname{Hom}(Y, -)$ funktörüne kaç doğal dönüşüm vardır? Bunlardan biri bir izomorfizma mıdır?
4. Bir $X$ kümesini, tabanı $X$ olan $K X$ vektör uzayına gönderen funktör, $U$ unutkan funktörünün sol eşleniğidir. Birimi ve kobirimi betimleyin. İki üçgen özdeşliğini yazın ve her birini elemanlar üzerinde kontrol edin.
5. Bir monoidal kategoride $((A \otimes B) \otimes C) \otimes D$'den $A \otimes (B \otimes (C \otimes D))$'ye birleştiricilerden oluşan iki yol vardır. Her yol hangi nesnelere uğrar? Her yol kaç birleştirici kullanır? Beşgen ne söyler?
6. Bir $G$ grubu bir $X$ kümesi üzerinde sağdan, bir $Y$ kümesi üzerinde soldan etki ediyor. $\mathsf{B}G$ üzerindeki $(\ast, \ast) \mapsto X \times Y$ funktörünün koucunu $X \times Y$'nin bir bölümü olarak betimleyin. $G$'nin iki elemanı varsa ve $X$ ile $Y$'nin ikisi de takas etkisiyle $\{1, 2\}$ ise koucun kaç elemanı vardır?

## Temsiller

7. $V$ ve $W$, bir $G$ grubunun bir $K$ cismi üzerindeki temsilleri olsun. $g \in G$, $V \otimes W$ üzerinde, $V^*$ dual uzayı üzerinde ve $\operatorname{Hom}(V, W)$ üzerinde nasıl etki eder? $V^*$ üzerindeki etkide neden $g$'nin tersi ortaya çıkar? $G$, $\operatorname{Hom}(V, W)$'nin hangi elemanlarını sabit bırakır?
8. $S_3$'ün $\mathbb{C}$ üzerindeki indirgenemez karakterlerinin $1$, $(1\,2)$ ve $(1\,2\,3)$ sınıflarındaki değerleri $(1, 1, 1)$, $(1, -1, 1)$ ve $(2, 0, -1)$'dir. $V$, boyutu 2 olan temsil olsun. $V \otimes V$ ve $V \otimes V \otimes V$'yi ayrıştırın.
9. Mertebesi 2 olan $\{1, g\}$ grubu $K^2$ üzerinde $g \mapsto \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ile etki ediyor; burada $K$'nin karakteristiği 2'dir. Bütün değişmez alt uzayları bulun. Bu neden Maschke teoremiyle çelişmez? İspatının hangi adımı geçersiz olur?
10. $\chi$, mertebesi 8 olan $D_4$ grubunun derecesi 2 olan indirgenemez karakteri olsun. $1$'deki değeri $2$, yarım dönüşteki değeri $-2$, başka yerlerde $0$'dır. $Q_8$ grubunun, yarım dönüşün yerine $-1$ alınarak, aynı değerleri olan bir karakteri vardır. İki grup için de $\frac18 \sum_g \chi(g^2)$'yi hesaplayın. İki sayı ne söyler?
11. 4'ün bölüntülerini listeleyin. Bunların her biri için $S_4$'ün indirgenemez temsilinin derecesini kanca uzunluğu formülüyle bulun ve karelerin toplamını kontrol edin. $(3, 1)$'e ait temsilin $S_3$'e kısıtlanışı nedir?

## Modüller ve tensör çarpımları

12. $\mathbb{Z}/4 \otimes_{\mathbb{Z}} \mathbb{Z}/6$'yı hesaplayın. Sonra birebir $\mathbb{Z} \to \mathbb{Z}$, $x \mapsto 2 x$ dönüşümünün $\mathbb{Z}/2$ ile tensör çarpımını alın. Sonuç birebir midir? $- \otimes_{\mathbb{Z}} \mathbb{Z}/2$ funktörünün nasıl bir tamlığı vardır?
13. $K$ bir cisim ve $A = K[x]/(x^2)$ olsun. $A$ $A$-modülünün bütün alt modüllerini ve uzunluğunu bulun. $A$ yarı basit bir halka mıdır? $K = A/(x)$ modülü projektif midir?
14. $V$, standart tabanı $\mathbf{e}_1, \mathbf{e}_2$ ve dual tabanı $\mathbf{e}^1, \mathbf{e}^2$ olan $K^2$ uzayı olsun. $V \otimes V^*$'ın $\mathbf{e}_1 \otimes \mathbf{e}^1 + \mathbf{e}_2 \otimes \mathbf{e}^2$ elemanına hangi $V \to V$ doğrusal dönüşümü karşılık gelir? Bu eleman neden tabana bağlı değildir? $f$'nin matrisi $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ olsun. $f$'yi $V \otimes V^*$'ın bir elemanı olarak yazın ve izini daralmayla hesaplayın. $f \otimes f$'nin izi nedir?

## Üreteçler ve bağıntılar

15. Bir grubun üreteçleri $s$, $t$ ve bağıntıları $s^2 = 1$, $t^2 = 1$ ve $s t s = t s t$'dir. En çok 6 elemanı olduğunu ve $S_3$'e izomorf olduğunu gösterin. Şimdi $s^2 = 1$ ve $t^2 = 1$ bağıntılarını bırakın. Yeni grubun sonsuz olduğunu gösterin.

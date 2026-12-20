---
title: Markov zincirleri, çizgeler ve diferansiyel denklemler
source: content/A1-linear-algebra/09-markov-graphs-odes/index.md
source_hash: "1ee2474e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok süreç, doğrusal bir kurala göre adım adım ya da andan ana değişir. Bir nüfusun gelecek yıl şehirdeki ve banliyödeki payları, bu yılki payların sabit bir bileşimidir. Bir web sayfasının sırası, ona bağlantı veren sayfaların sıralarının ağırlıklı toplamıdır. Kimyasal bir tepkimede ya da avcı-av modelinde iki niceliğin değişim hızları, bir denge noktasının yakınında bu iki niceliğin bileşimleridir. Her durumda bir $A$ matrisi bir $\mathbf{x}$ durumunu hareket ettirir ve durumun uzun vadede nereye gittiğini sorarız.

::: figure fig:dynamics-opening {fig=a1-dynamics-opening width=0.75}
$A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ için $\mathbf{x}' = A\mathbf{x}$ akışı. Her eğri bir çözümdür ve oklar yönünü gösterir. İki özdoğru (vurgu renginde) düz çözümler taşır: $(1, 2)$ noktasından geçen doğru üzerinde çözümler $e^{3t}$ gibi dışarı doğru, $(1, -2)$ noktasından geçen doğru üzerinde ise $e^{-t}$ gibi içeri doğru hareket eder. Diğer her çözüm ikinci doğru boyunca gelir ve birinci doğru boyunca uzaklaşır.
:::

@fig:dynamics-opening, bir diferansiyel denklem sistemi için yanıtı gösteriyor. Çözümler kıvrılır, ama iki doğru düz çözümler taşır: $A$'nın özdoğruları. Bunlardan birinin boyunca çözüm $e^{3t}$ gibi büyür, ötekinin boyunca $e^{-t}$ gibi azalır. Burada 3 ve $-1$ özdeğerlerdir. Her çözüm bu ikisinin bileşimidir, bu yüzden uzun vadede her çözüm büyük özdeğerin özdoğrusunu izler. Bölümün tamamının fikri budur: Bölüm 8'deki özdeğerler ve özvektörler uzun vadeli davranışı belirler.

Bölüm üç tür sistemi ele alır. Bir Markov zinciri, olasılıkları, sütunlarının toplamı 1 olan bir matrisle hareket ettirir. Böyle bir matrisin her zaman 1 özdeğeri vardır ve özvektörü, zincirin yaklaştığı durağan durumdur. PageRank ile web sayfalarının sıralanması bunun bir örneğidir. Bir çizgenin Laplace matrisi vardır. Bu matrisin sıfır uzayı çizgenin parça sayısını sayar, ikinci özdeğeri ise çizgenin ne kadar iyi bir bütün oluşturduğunu ölçer. $\mathbf{x}' = A\mathbf{x}$ diferansiyel denklem sisteminin çözümü, matris üsteli ile $e^{tA}\mathbf{x}_0$ olur ve $A$'nın özdeğerlerinin gerçek kısımları çözümlerin büyüyüp büyümeyeceğini ya da sönüp sönmeyeceğini belirler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Markov zincirini $\mathbf{x}_{k+1} = P\mathbf{x}_k$ olarak yazmak, durağan durumunu bulmak ve zincirin ona ne zaman yakınsadığını söylemek;
- küçük bir web için PageRank matrisini kurmak ve sıraları kuvvet yöntemiyle hesaplamak;
- bir çizgenin geliş ve Laplace matrislerini yazmak ve bağlantılı parça sayısını Laplace matrisinin sıfır uzayından okumak;
- $\mathbf{x}' = A\mathbf{x}$ denklemini $A$'nın özvektörlerinden çözmek ve $2 \times 2$ bir sistemin faz portresini çizmek;
- köşegenleştirilebilir bir matris için ve köşegenleştirilemeyen birkaç matris için $e^{tA}$ değerini hesaplamak;
- bir diferansiyel denklemin ya da bir yinelemenin kararlı olup olmadığına özdeğerlerden karar vermek.

## Ön koşullar

Bölüm 8'deki [[eigenvalue|özdeğerler]]i, [[eigenvector|özvektörler]]i ve [[diagonalizable|köşegenleştirilebilir]] matrisleri bilmeniz gerekir. Bunlarla birlikte @sec:recurrences kısmındaki $A^k = PD^kP^{-1}$ formülünü, @sec:power-method kısmındaki kuvvet yöntemini ve @sec:complex-eigenvalues kısmındaki gerçek biçimi de bilmelisiniz. Bölüm 3'ten bir çizgenin [[adjacency-matrix|komşuluk matrisi]]ni ve @sec:walks kısmındaki yürüyüşleri bilmeniz gerekir. @sec:laplacian, Bölüm 4'teki [[null-space|sıfır uzayı]]nı ve bir not için Bölüm 12'deki spektral teoremi kullanır. @sec:linear-odes ve @sec:matrix-exponential biraz analiz kullanır: $e^{at}$, $\cos t$ ve $\sin t$ fonksiyonlarının türevi, çarpım kuralı ve bir aralıkta türevi sıfır olan fonksiyonun sabit olduğu gerçeği. Her kısım bu bilgilerden hangisini kullandığını söyler.

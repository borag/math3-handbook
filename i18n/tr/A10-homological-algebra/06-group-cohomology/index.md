---
title: "Grup kohomolojisi ve Galois kohomolojisi"
source: content/A10-homological-algebra/06-group-cohomology/index.md
source_hash: "d5d29412"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi $8$ olan dört grubun, mertebesi $4$ olan ve bölüm grubunun mertebesi $2$ olan devirli bir normal alt grubu vardır: $C_8$, $C_4 \times C_2$, $D_4$ dihedral grubu ve $Q_8$ kuaterniyon grubu. @fig:grco-opening içindeki resim onları gösterir. İlk iki grupta alt grup merkezîdir, dolayısıyla bölüm grubunun onun üzerindeki etkisi aşikârdır. Son ikisinde bölüm grubu, tersini alarak etki eder. Demek ki etki listeyi iki çifte ayırır. Liste tamam mıdır? Peki, alt grubu, bölüm grubu ve etkisi aynı olan bir çiftin iki grubunu ayıran nedir?

::: figure fig:grco-opening {fig=a10-grco-opening width=0.95}
Tek bir çekirdek üzerinde dört grup. Her grupta soldaki halka, mertebesi $4$ olan $\langle x \rangle$ alt grubudur; sağdaki halka ise onun öteki yan kümesidir. Ok, yan kümenin bir $u$ elemanından onun $u^2$ karesine götürür. Kare alt gruptadır ve her satırdaki iki grubu ayırır.
:::

Cevap, mertebesi $2$ olan bir grubun tek bir elemanıdır. Bu grup, bölüm grubunun, değerleri alt grupta olan ikinci kohomoloji grubudur. Bir $G$ grubunun kohomolojisi, sabit kalan elemanları alan $A \mapsto A^G$ funktörünün türetilmiş funktörlerinden oluşur. Birinci grubu tümleyenleri, ikinci grubu genişlemeleri sayar. Onu devirli gruplar ve serbest gruplar için hesaplar, bir grubu alt gruplarıyla karşılaştırır ve sınıfları çarparız. Son iki kısım bunların hepsini Galois gruplarına uygular. Orada birinci grup Hilbert 90 teoremini açıklar, ikincisi ise bir cismin Brauer grubudur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $H^n(G, A)$ ve $H_n(G, A)$'yı tanımlamak ve bunları bar çözülümüyle hesaplamak;
- devirli grupların ve serbest grupların kohomolojisini her modülle bulmak;
- tümleyenleri çaprazlanmış homomorfizmalarla, çekirdeği değişmeli olan genişlemeleri çarpan kümeleriyle betimlemek;
- kısıtlamayı, kokısıtlamayı ve Shapiro lemmasını kullanmak ve Sylow alt gruplarına geçmek;
- kohomoloji sınıflarını çarpmak ve sonlu grupların bir limitine geçmek;
- Hilbert 90 teoremini Noether'in biçiminde ispatlamak ve bir Galois genişlemesinin parçaladığı cebirleri betimlemek.

## Ön koşullar

Bölüm 4'ten [[derived-functor|türetilmiş funktörler]] ve boyut kaydırma, Bölüm 5'ten de Ext ve Tor'un iki değişkenden herhangi birinin çözülümüyle hesaplanabildiği gerekir. A3'ten yarı direkt çarpımları ve tümleyenleri (@def:sdp-semidirect, @def:sdp-complement), serbest grupları (@def:pres-free-group) ve Sylow teoremlerini kullanırız. Sondaki iki bağlantı kısmı A5'ten Galois genişlemelerini anımsatır. @sec:grco-brauer kısmı ayrıca A6, Bölüm 13'teki merkezî basit cebirleri kullanır.

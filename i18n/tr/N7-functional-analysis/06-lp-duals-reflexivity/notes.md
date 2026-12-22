---
title: "Notlar"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/notes.md
source_hash: "7294fc31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frigyes Riesz, $L^p[a, b]$ uzaylarını 1910'da tanıttı ve $1 < p < \infty$ için duallerini buldu [@riesz1910]. Soyut ölçülerden ve Radon-Nikodym teoreminden önce, $[a, b]$ üzerindeki Lebesgue integraliyle çalıştı. Bir fonksiyoneli $F(x) = \varphi(\mathbf{1}_{[a, x]})$ fonksiyonu yoluyla yazdı ve @exr:refl-riesz1910 alıştırmasındaki gibi onun farklarını sınırladı. Kısım 6.2'nin Radon-Nikodym teoremiyle olan ispatı daha sonra geldi. $1 < p < \infty$ için bu ispat, $\sigma$-sonlu olsun olmasın, her ölçü için işe yarar.

Eduard Helly 1912'de $C[a, b]$ üzerinde bir moment problemini çözdü: verilen fonksiyonlarda verilen değerleri alan ve normu için bir sınırı olan bir fonksiyonel bulun [@helly1912]. Onun koşulu, uzay ile dualinin rolleri değiştirilmiş olarak, @lem:refl-helly lemmasının 2. koşulunun biçimindedir. Hans Hahn aynı soruyu 1927'de normlu uzaylarda ele aldı [@hahn1927]. Aynı makalede, kanonik gömmesi örten olan bir uzaya regüler dedi; bu, bugünün refleksif uzayıdır. Banach'ın 1932 tarihli kitabı klasik uzayların duallerini verir [@banach1932].

James A. Clarkson düzgün dışbükey uzayları 1936'da tanıttı ve $L^p$'nin $1 < p < \infty$ için düzgün dışbükey olduğunu ispatladı [@clarkson1936]. David Milman 1938'de her düzgün dışbükey Banach uzayının regüler olduğunu ispatladı [@milman1938]. B. J. Pettis 1939'da, bağımsız olarak, başka bir ispat verdi [@pettis1939]. Kısım 6.5'teki ispat, Helly lemmasıyla, ikinci dualin bir vektörünü $X$'in vektörleriyle sonlu sayıda fonksiyonel üzerinde karşılaştırır.

Robert C. James uzayını 1951'de kurdu [@james1951]. Bu uzay, ikinci dualine izometrik olan bir uzayın refleksif olup olmadığı sorusunu yanıtladı. James 1964'te, her sınırlı fonksiyonelin normuna ulaşıldığında bir Banach uzayının refleksif olduğunu ispatladı [@james1964]. Theophil H. Hildebrandt [@hildebrandt1934] ile Grigorii Fichtenholz ve Leonid Kantorovich [@fichtenholzkantorovich1934] 1934'te, sınırlı fonksiyonlardan oluşan bir uzayın dualini sonlu toplamsal küme fonksiyonlarıyla betimledi. Kôsaku Yosida ve Edwin Hewitt 1952'de bu küme fonksiyonlarını genel bir ölçü için inceledi [@yosidahewitt1952]. Dışbükeylik modülünün birim vektörlerle olan formülü [@goebelkirk1990] kaynağındadır.

## Buradan nereye

Bölüm 7 zayıf topolojileri inceler. @eq:refl-helly-bidual, $X$'in birim yuvarının $X^{**}$'ın birim yuvarında daha zayıf bir topolojiye göre yoğun olduğunu söyler ve bu, Goldstine teoremidir. Bir Banach uzayı, ancak ve ancak kapalı birim yuvarı zayıf topolojide kompakt ise refleksiftir. Demek ki refleksif bir uzayda her sınırlı dizinin zayıf yakınsayan bir alt dizisi vardır. Bu, dışbükey fonksiyonellerin minimum noktalarını verir ve @prop:refl-attain önermesinin ikinci bir ispatını verir. Örneğin, bir sınır koşuluyla birlikte $\int_0^1 \big( |f'|^p + |f|^p \big)$ gibi bir integralin, $1 < p < \infty$ iken @ex:refl-sobolev örneğinin $W^{1,p}$ uzayında bir minimum noktası vardır. $p = 1$ için aynı problemin mutlak sürekli fonksiyonlar arasında bir çözümü olmayabilir.

## Başka kitaplar

[@folland1999, Kısım 6.2], $L^p$'nin duallerini, Kısım 6.2'deki gibi Radon-Nikodym teoremiyle bulur. [@brezis2011, Bölüm 3] refleksif uzayları inceler ve Milman-Pettis teoremini zayıf topolojilerle ispatlar. [@brezis2011, Bölüm 4], bu bölümdekinin ters sırasıyla, $L^p$'nin refleksif olduğunu düzgün dışbükeylikle ispatlar ve sonra dualini bulur. [@albiackalton2016] James uzayını ve ikinci dualini ayrıntılı olarak ele alır.

Mathlib'de [@mathlib2026] kanonik gömme `NormedSpace.inclusionInDoubleDual`'dır ve `NormedSpace.inclusionInDoubleDualLi`, @exr:refl-lean alıştırmasındaki gibi, doğrusal bir izometri olarak aynı dönüşümdür. $L^p$ ve $L^q$'nun sınırlı çift doğrusal eşleşmesi `ContinuousLinearMap.lpPairing`'dir ve $\lVert \varphi_g \rVert \le \lVert g \rVert_q$ sınırını verir. Düzgün dışbükey uzaylar `UniformConvexSpace` sınıfıdır ve her iç çarpım uzayı bunlardan biridir. Mathlib'de bu eşleşmenin dual üzerine örten olduğunu söyleyen bir önerme, refleksif normlu uzaylar ve Milman-Pettis teoremi yoktur.

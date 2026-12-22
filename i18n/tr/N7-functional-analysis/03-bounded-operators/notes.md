---
title: "Notlar"
source: content/N7-functional-analysis/03-bounded-operators/notes.md
source_hash: "d325138c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sınırlı operatörler integral denklemlerinden doğdu. Ivar Fredholm 1903'te, çekirdeği sürekli olan ikinci türden $f - T_k f = g$ denklemlerini sonlu doğrusal denklem sistemlerinin limitleri olarak çözdü [@fredholm1903]. David Hilbert'in 1904'ten 1910'a kadarki bildirileri integral denklemleriyle başladı [@hilbert1904]. 1906 tarihli dördüncüsü bunları sonsuz çoklukta değişkenli formlara dönüştürdü ve bir forma, $\sum x_i^2 \le 1$ için sınırlı kaldığında sınırlı dedi [@hilbert1906]. Issai Schur 1911'de @prop:bop-schur önermesindeki testi ispatladı ve Hilbert eşitsizliğindeki (@thm:bop-hilbert-inequality) en iyi sabitin $\pi$ olduğunu gösterdi [@schur1911].

İlk dualler 1907'de bulundu. Frigyes Riesz ve Maurice Fréchet, birbirinden bağımsız olarak, $L^2$ üzerindeki her sınırlı doğrusal fonksiyonelin bir iç çarpım olduğunu gösterdi [@riesz1907; @frechet1907]. Riesz 1909'da $C[a, b]$'nin dualini Stieltjes integralleriyle [@riesz1909], 1910'da $L^p$'nin dualini $L^q$ ile betimledi [@riesz1910]. $x - K x = y$ denklemleri üzerine 1918 tarihli makalesi, operatör normuyla birlikte $C[a, b]$ normlu uzayında çalıştı ve kompakt operatörler teorisini başlattı [@riesz1918].

Stefan Banach'ın 1932 tarihli kitabı [@banach1932], Banach uzayları arasındaki sınırlı operatörlerin uzayını kurdu ve bir uzayın dualine onun eşlenik uzayı dedi. Bu bölümdeki gibi, dizi ve fonksiyon uzayları üzerindeki sınırlı fonksiyonelleri sıraladı ve dualleri uzayları karşılaştırmak için kullandı.

## Buradan nereye

Bölüm 4, Hahn-Banach teoremiyle, her normlu uzayın çok sayıda sınırlı fonksiyoneli olduğunu ispatlar. $\ell^\infty$ üzerinde $\varphi_b$ biçiminde olmayan bir fonksiyonel kurar ve Kısım 4.7 onu bir Banach limiti yapar. Bölüm 5, Kısım 5.4'te sınırlı ters teoremini ve onunla @thm:bop-closed-range teoreminin karşıtını ispatlar. Bölüm 6, $L^p$ uzaylarının duallerini bulur; Bölüm 7, bir dual üzerindeki zayıf-yıldız topolojisini, Kısım 7.5'teki Alaoglu teoremiyle birlikte inceler. Bölüm 8 bir operatörün eşlenik operatörünü ve spektrumunu tanımlar ve Kısım 8.5 spektral yarıçap formülünü ispatlar. Bölüm 9 ve 10, $V$ ve $K$ gibi kompakt operatörleri inceler ve $K$ ile $V^* V$'yi köşegenleştirir.

## Başka kitaplar

[@folland1999, Kısım 5.1] sınırlı operatörleri ve dual uzayları tanımlar, [@folland1999, Kısım 7.3] ise $C_0(X)$'in dualini bulur. [@brezis2011, Bölüm 4] $L^p$ uzaylarının duallerini bulur ve $\ell^p$ uzayları bunun sayma ölçüsü durumudur.

Mathlib'de [@mathlib2026] sınırlı bir operatör, `ContinuousLinearMap.opNorm` normu ve onun `le_opNorm` sınırıyla birlikte, sürekli bir doğrusal dönüşüm olan `E →L[𝕜] F`'dir. Bir normlu uzayın duali `StrongDual 𝕜 E`'dir. `SeparatingDual.completeSpace_continuousLinearMap_iff` teoremi @thm:bop-complete teoremidir. `Units.isOpen`, tam bir normlu halkanın tersinir elemanlarının açık bir küme oluşturduğunu söyler ve `NormedRing.inverse_one_sub` Neumann serisidir. İzometrik izomorfizma `LinearIsometryEquiv`'dir. $\ell^q$ ile $\ell^p$'nin eşleşmesi, `lp.norm_dualPairing` sınırıyla `lp.dualPairing`'in özel bir durumudur. @thm:bop-dual-ellp teoremindeki gibi bu dönüşümün dual üzerine örten olduğu henüz Mathlib'de yoktur.

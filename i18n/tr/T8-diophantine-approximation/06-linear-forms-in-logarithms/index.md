---
title: Baker'in logaritmalarda doğrusal formlar teorisi
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/index.md
source_hash: "e8cb8d54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2$'nin bir kuvveti, $2^0 = 3^0$ dışında, hiçbir zaman $3$'ün bir kuvveti değildir. Bu ikisi birbirine ne kadar yakın olabilir? @fig:dbak-powers içinde neredeyse buluşan iki işaret arıyoruz.

::: figure fig:dbak-powers {fig=t8-dbak-powers width=0.95}
Logaritmik ölçekte $2$'nin kuvvetleri (doğrunun üstünde) ve $3$'ün kuvvetleri (doğrunun altında). $2^3$ ve $3^2$'den sonra neredeyse buluşan ilk işaretler $2^8$ ve $3^5$'tir. Sonrakiler $2^{19}$ ve $3^{12}$'dir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yükseklikleri ve Mahler ölçülerini hesaplamak ve derecesi ve yüksekliği sınırlı olan bütün sayıları listelemek;
- logaritmaların bağımsızlığı üzerine Baker teoremini ispatlamak;
- logaritmalarda bir doğrusal form için açık bir alt sınırın sabitini okumak;
- üssü bilinmeyen bir denklemi, ilk sınırdan bir tabloya kadar, eksiksiz çözmek.

## Ön koşullar

Bölüm 3'ten $\pi$'nin aşkınlığı (@thm:dliu-pi) gerekir. Bölüm 5'ten [[siegel-lemma|Siegel lemması]] (@cor:dgsc-siegel-number-field) ve [[liouville-inequality|Liouville eşitsizliği]] (@lem:dgsc-liouville) gerekir. T2'den bir [[number-field|sayı cisminin]] yerleri (@thm:padl-places), T1'den [[continued-fraction|sürekli kesirler]] gerekir. N5'ten maksimum ilkesi (@thm:cif-maximum-modulus) gerekir.

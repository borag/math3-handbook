---
title: "Kuazi koherent demetler"
source: content/G13-schemes/08-quasi-coherent-sheaves/index.md
source_hash: "ac0735b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k[x, y]$'nin $(x, y)$ ideali, orijinde sıfır olan polinomlardan oluşur. Düzlemin bir $P$ noktasının yakınında kaç üretece ihtiyacı vardır? $P$ orijin değilse $x$ ya da $y$, $P$'nin yakınında tersinirdir ve tek bir üreteç yeter. Orijinde iki üreteç gerekir (@fig:qcoh-opening). Demek ki tek bir modül, düzlem üzerinde bir vektör uzayları ailesi verir ve bunların boyutu sabit değildir.

::: figure fig:qcoh-opening {fig=g13-qcoh-opening width=0.8}
$(x, y)$ idealinin, $\mathbb{F}_7$ üzerindeki düzlemin noktalarının yakınında ihtiyaç duyduğu üreteçlerin sayısı. Yatay ve dikey koordinat $-3$'ten $3$'e gider. Sayı $48$ noktada $1$, orijinde ise $2$'dir.
:::

Bir $A$ halkası üzerindeki bir modül bu yolla $\operatorname{Spec} A$ uzayı üzerinde bir nesne olur. Bu bölüm onu kurar. Nesne bir demettir, $D(f)$ üzerindeki kesitleri $M_f$'nin elemanlarıdır ve bir noktadaki lifi, kalan sınıfı cismi üzerinde bir vektör uzayıdır. Afin olmayan bir şema üzerinde böyle demetleri yapıştırırız. Sonuç bir *kuazi koherent demettir*. Modüller bir halka için ne ise, bu demetler bir şema için odur.

Bölüm boyunca bize üç soru yol gösterir. Modüllerle hangi işlemler yapıştırmadan sonra da kalır? Liflerin boyutu demet hakkında ne söyler? Ve fonksiyonların yalnızca sabitler olduğu projektif uzay üzerinde kesitleri nasıl bulursunuz?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülden bir demet yapmak ve modülü demetten geri almak;
- verilen bir modül demetinin kuazi koherent olup olmadığına karar vermek;
- kuazi koherent demetlerin direkt görüntülerini, geri çekmelerini, tensör çarpımlarını ve liflerini hesaplamak;
- kapalı alt şemaları ideal demetleriyle, afin morfizmaları ise cebir demetleriyle betimlemek;
- bir demetin yerel serbest olduğunu ispatlamak için liflerin rankını kullanmak;
- herhangi bir halka üzerindeki projektif uzayda $\mathcal{O}(d)$ demetlerinin bütün kesitlerini bulmak;
- $\mathbb{P}^n$'nin bir kapalı alt şeması üzerindeki bir koherent demetin bir burgudan sonra yeterince kesiti olduğunu ispatlamak.

## Ön koşullar

Bu kitabın Bölüm 1-5'i gerekir; en başta @thm:aff-exact teoreminin tam dizisi, kuazi kompakt ve kuazi ayrılmış şemalar (@sec:schm-qcqs), kapalı alt şemalar (@thm:fpr-closed-affine) ve afin morfizmalar (@def:mph-affine). F6'dan demetlerin çekirdekleri, koçekirdekleri ve tam dizileri (Bölüm 12) gerekir. A7'den metin yerelleştirmeyi, bir modülün desteğini ve Nakayama lemmasını (Bölüm 2), dereceli modülleri (Bölüm 9) ve yerel serbest modülleri (Bölüm 12) kullanır. G7'nin $\mathcal{O}(d)$ doğru demetleri (Kısım 12.8) son parçada geri gelir.

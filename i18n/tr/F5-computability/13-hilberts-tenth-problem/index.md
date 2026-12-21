---
title: "Hilbert'in onuncu problemi"
source: content/F5-computability/13-hilberts-tenth-problem/index.md
source_hash: "cfd8172b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1900 yılında Hilbert, tam sayı katsayılı bir polinom denkleminin tam sayılarda çözümü olup olmadığına karar veren bir yöntem istedi. Yetmiş yıl sonra cevap hayır çıktı. Bu bölüm bunun arkasındaki teoremi ispatlar: Bölüm 8'deki h.s. kümeler, tam olarak polinom denklemleriyle tanımlanan kümelerdir.

::: figure fig:mrdp-opening {fig=f5-mrdp-opening width=1.0}
İspatın planı. Pell dizileri kuvvetler gibi büyür, bu yüzden üs alma Diofant'tır. Sınırlı bir evrensel niceleyici, Çin kalan teoremiyle tek bir sayıya sığdırılabilir. İkisi birlikte her $\Sigma_1$ formülünü bir denkleme çevirir. Bölüm 1'deki yazmaç makineleri, kesikli çizgiyle gösterilen ikinci bir yol verir. Bu yol sınırlı niceleyici adımının yerini alır ama yine de üs almaya ihtiyaç duyar.
:::

İspat, Davis, Putnam, Julia Robinson ve Matiyasevich'in yirmi yıla yayılan çalışmalarını birleştirir. Ciltte bir çemberi kapatır: bir program, bir $\Sigma_1$ formülü ve bir polinom artık aynı kümeleri tanımlar. Go paketi `examples/F5/dioph` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Diofant kümelerini tanımlamak ve bileşik sayılar gibi kümelerin Diofant olduğunu göstermek;
- ispatın ihtiyaç duyduğu Pell dizisi olgularını, aralarında aşağı inme lemması da olmak üzere, ispatlamak;
- $m = n^k$ bağıntısının Diofant olduğunu ispatlamak;
- sınırlı bir evrensel niceleyiciyi Çin kalan teoremiyle kaldırmak;
- MRDP teoremini iki yolla ispatlamak ve Hilbert'in onuncu probleminin algoritmasının olmadığını çıkarmak;
- asal sayılar için bir polinom ve bir evrensel Diofant denklemi türetmek.

## Ön koşullar

Yazmaç makineleri ve eşleme fonksiyonu (@def:rgm-program, @def:rgm-configuration, @alg:rgm-pair), h.s. kümeler (@def:cenum-ce, @thm:cenum-equivalent-forms, @prop:cenum-k-ce), $\Sigma_1$ formülleri (@def:ginc-sigma-one, @thm:ginc-ce-sigma-one) ve sınırlı formüller (@def:pa-delta-zero). T1'deki Pell denklemi (@def:pell-equation) yardımcı olur ama gerekli değildir.

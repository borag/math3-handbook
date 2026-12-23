---
title: "Proj ve projektif morfizmalar"
source: content/G13-schemes/07-proj/index.md
source_hash: "2a109878"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(2/3, 5/7)$ ikilisi, $\mathbb{Q}$ üzerindeki afin düzlemin bir noktasıdır. $\mathbb{Z}$ üzerinde bir nokta değildir ve hiçbir ortak payda yardımcı olmaz, çünkü ikilinin bir katı başka bir noktadır. Projektif doğruda ise $(2/3 : 5/7)$ ikilisi yalnızca bir orandır. $21$ ile çarpabiliriz ve nokta, koordinatları tam sayı olan $(14 : 15)$ olur. Aynısı $\mathbb{P}^n$'nin her rasyonel noktası (@fig:prj-opening) ve homojen denklemlerin her çözümü için de işler.

::: figure fig:prj-opening {fig=g13-prj-opening width=0.95}
$\mathbb{P}^1(\mathbb{Q})$'nun, ilkel tam sayı vektörlerinin bileşenlerinin mutlak değeri en çok $4$ olan $24$ noktası. Her nokta orijinden geçen bir doğrudur ve onun iki ilkel vektöründen birini işaretleriz. Küçük noktalar işaretlenmemiş tam sayı vektörleridir. Bunlar $0$ ve işaretli olanların katlarıdır.
:::

Demek ki bir halka üzerindeki homojen denklemler, hiçbir asalda nokta kaybetmeyen şemalar tanımlar. Bu bölüm onları kurar. Girdi, örneğin $\mathbb{Z}[x, y, z]/(x^2 + y^2 - z^2)$ gibi, bir $S_\bullet$ dereceli halkasıdır. Çıktı bir $\operatorname{Proj} S_\bullet$ şemasıdır. Noktaları homojen asal ideallerdir, fonksiyonları ise yerel olarak, payı ve paydası aynı dereceden olan kesirlerdir. Bir dereceli halka bunların hepsini bir kerede söyler ve her seferinde $n + 1$ parçayı elle yapıştırmayız.

Ana sonuç, $\mathbb{P}^n_S$'nin kapalı alt şemalarının $S$ üzerinde has olmasıdır. Onu iki kez ispatlarız. Birinci ispat Bölüm 6'dan bilinir: bir noktayı hareket ettirir ve limitini alır. İkincisi koordinatları yok eder ve kapalı bir kümenin görüntüsü için denklemler de verir. Sonra başka türden bir dereceli halka, bir idealin kuvvetlerinin toplamını kullanırız. Onun Proj'u bir patlatmadır; şimdi yalnızca bir noktanın değil, herhangi bir kapalı alt şemanın patlatmasıdır. Bölümün sonunda üç boyutlu bir varyete, has bir şemanın projektif olmak zorunda olmadığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ağırlıklı koordinatlar için de, $\operatorname{Proj} S_\bullet$'nin parçalarını ve bunların halkalarını bulmak;
- iki homojen idealin aynı kapalı alt şemayı tanımlayıp tanımlamadığına karar vermek;
- homojen denklemlerle verilen bir şemanın liflerini ve taban değişimlerini almak;
- projektif uzayın has olduğunu iki yolla ispatlamak ve kapalı bir kümenin görüntüsü için denklemler bulmak;
- projektif şemaların çarpımlarını bir projektif uzayın içine gömmek;
- bir patlatmanın parçalarını, istisnai bölenini ve bir öz dönüşüğü hesaplamak;
- Chow lemmasını ifade etmek ve Hironaka'nın üç boyutlu varyetesinin neden has olduğunu ve projektif olmadığını söylemek;
- bir doygunlaştırmayı Gröbner tabanlarıyla hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 3-6'sı gerekir. En çok kullanılan sonuçlar projektif uzayın parçaları (@def:schm-projective-space), kapalı alt şemalar ve taban değişimi (Bölüm 4), sonlu morfizmalar (Bölüm 5) ve değerleme ölçütüdür (@thm:vlc-proper). A7'den [[graded-ring|dereceli halkalar]] ve [[homogeneous-ideal|homojen idealler]] (@sec:hsam-graded), Rees cebirleri (@def:acmp-rees-algebra) ve yok etme (@thm:grob-elimination) gerekir. G7'nin Bölüm 3 ve 9'u tam varyeteleri ve noktalardaki patlatmaları ele alır. Modül demetlerini ya da doğru demetlerini kullanmayız. Bunlar Bölüm 8 ve 9'da gelir.

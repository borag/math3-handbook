---
title: "$T^*Q$ üzerinde Hamilton mekaniği"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/index.md
source_hash: "32c00b4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sarkacın faz portresi neden açı ile hızı değil de $q$ açısı ile $p$ momentumunu kullanır? @fig:hmec-opening içindeki sarkaç için iki resim yalnızca düşey eksenin ölçeğinde farklıdır. Çoğu sistemde daha çok farklıdırlar. $(q, p)$ değişkenlerindeki bir akış, durumlardan oluşan her bölgenin alanını korur; $(q, v)$ değişkenlerinde ise korumayabilir. Bu bölüm mekaniği hızlardan momentumlara taşır.

::: figure fig:hmec-opening {fig=c8-hmec-opening width=0.9}
$H = \frac12p^2 - \cos q$ sarkacının $q$ ve $p$ düzlemindeki faz portresi. Yörüngeler durgun durumun etrafında saat yönünde dolaşır. $p = \pm 2\cos(q/2)$ ayırıcı eğrisi, salınımları (boyalı) dönmelerden ayırır. İçindeki durumlar, alanı $16$ olan bir bölge oluşturur.
:::

Momentum bir kovektördür: bir hız alır ve bir sayı verir. Demek ki $(q, p)$ durumları $T^*Q$ kotanjant demetini oluşturur. $L$'nin hıza göre türevi $TQ$'yu $T^*Q$'ya taşır ve Lagrange denklemlerini Hamilton denklemlerine dönüştürür. Bunlar birinci mertebedendir ve hepsini bir $H$ fonksiyonu verir. $T^*Q$ demetinin, böyle her akışın koruduğu bir $\omega$ $2$-formu vardır. Buradan, faz uzayının hacmi hakkındaki Liouville teoremini ve Poincaré'nin, sınırlı bir bölgede bazı durumların tekrar tekrar geri geldiğini söyleyen teoremini elde ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lagranjiyenin Legendre dönüşümünü hesaplamak ve ne zaman tersi pürüzsüz olan birebir örten bir dönüşüm olduğunu söylemek;
- dışbükey bir fonksiyonun Legendre dönüşümünü elle ve Newton yöntemiyle bulmak;
- $L$'den $H$'ye ve geriye geçmek ve bir sistemin Hamilton denklemlerini yazmak;
- bu denklemlerin neden $Q$'nun her haritasında aynı biçimde olduğunu açıklamak ve onları küre üzerinde okumak;
- bir Hamilton akışının faz uzayının hacmini koruduğunu ispatlamak ve sürtünmenin onu nasıl küçülttüğünü görmek;
- bir akışın taşıdığı, durumlardan oluşan bir bölgenin alanını hesaplamak;
- Poincaré geri dönüş teoremini ispatlamak ve neyi iddia etmediğini söylemek;
- bir gezegenin, manyetik alandaki bir yükün ve bir küresel sarkacın Hamilton fonksiyonunu yazmak.

## Ön koşullar

Bölüm 2'den $TQ$ üzerindeki Lagrange denklemleri (@thm:lagm-coordinate-free), doğal sistemler (@def:lagm-natural-system) ve enerji fonksiyonu (@def:lagm-energy-function) gerekir. G4'ten doğal haritalarıyla birlikte [[cotangent-bundle|kotanjant demet]] (@def:tgt-cotangent-bundle), $\omega$ kanonik formu (@thm:dfm-symplectic-canonical) ve akışlar (@thm:vff-fundamental-flows) gerekir. N4'ten [[hamiltonian-system|Hamilton sistemleri]] (@def:lyap-hamiltonian), varyasyon denklemi (@thm:dep-differentiable) ve hareket eden bir bölgenin hacmi (@prop:dep-volume) gerekir. N2'den $\mathbb{R}^n$ üzerindeki [[convex-function-rn|dışbükey fonksiyonlar]] ve değişken değiştirme (@thm:change-of-variables) gerekir.

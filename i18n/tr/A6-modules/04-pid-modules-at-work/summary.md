---
title: Özet
source: content/A6-modules/04-pid-modules-at-work/summary.md
source_hash: "3595a9d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Smith normal biçimi, satır ve sütun hareketleriyle bulunur ve minörlerle kontrol edilir. Bu işlem $\mathbb{Z}$ üzerinde ve $F[x]$ üzerinde yapılır, $P$ ve $Q$ matrisleri de kaydedilir (@sec:pidm-by-hand).
- Üreteçler arasındaki bağıntıların listesi bir matristir ve bu matrisin Smith normal biçimi değişmeli grubu verir. Mertebesi $n$ olan gruplar, $n$'nin üslerinin bölüntülerine karşılık gelir. Bu yüzden mertebesi $360$ olan altı grup vardır (@prop:pidm-count-360).
- Bir tam sayı matrisini Hermite normal biçimine getirmek için satır hareketleri yeter. Bu biçim yalnızca satırların gerdiği alt gruba bağlıdır (@def:pidm-hermite-form, @thm:pidm-hermite). Smith normal biçimi, $Ax = b$ denklemini tam sayılarda çözer ve $Ax = 0$ çözümlerinin bir tabanını verir (@thm:pidm-integer-systems).
- Bağlantılı bir çizgenin kritik grubu, indirgenmiş Laplace matrisinin $\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$ eş çekirdeğidir. Mertebesi, indirgenmiş Laplace matrisinin determinantına eşittir (@def:pidm-critical-group, @thm:pidm-critical-order). $K(C_n) \cong \mathbb{Z}/n$ ve $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$ olur. Çip ateşleme kararlı bir duruma ulaşır ve her sınıfta bir kalıcı konfigürasyon vardır (@prop:pidm-stabilize, @thm:pidm-recurrent-group).
- $xI - A$ matrisinin Smith normal biçimi, $A$'nın rasyonel biçimini ve Jordan biçimini verir ve benzerliğe karar verir (@sec:pidm-canonical).
- Kaydırma $x$ olarak alındığında, bir doğrusal indirgeme bağıntısının çözümleri bir $k[x]$-modülü oluşturur. Katlılığı $m$ olan bir $\lambda$ kökü, $n^j\lambda^n$ terimlerini verir, $j < m$ (@thm:pidm-recurrence). Türev aynı biçimde $t^je^{\lambda t}$ terimlerini verir (@prop:pidm-exp-jordan).
- Esas ideal bölgelerinin ve sonlu üreteçli modüllerin dışında teorem geçersizdir: $k[x, y]$ içindeki $(x, y)$ ideali ayrışmaz ve serbest değildir (@prop:pidm-xy-not-free). $\mathbb{Q}$ ve $\mathbb{Z}^{\mathbb{N}}$ de serbest değildir (@thm:pidm-baer-specker).

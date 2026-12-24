---
title: Bir burgu
source: content/G17-geometric-group-theory/10-mapping-class-groups/01-mcgs-opening.md
source_hash: "04bcb31c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S^1 = \mathbb{R}/\mathbb{Z}$ olsun ve $A = S^1 \times [0, 1]$ dairesel halka olsun. Onu düzleme $(\theta, t) \mapsto (t + 1)e^{2\pi i\theta}$ ile yerleştiririz, dolayısıyla $t = 0$ iç çemberdir. Şu dönüşüm
$$ T \colon A \to A, \qquad T(\theta, t) = (\theta + t,\ t) $$ {#eq:mcgs-model-twist}
bir homeomorfizmadır. $t = 0$ olan her noktayı sabit bırakır, $t = 1$ olan her noktayı da sabit bırakır, çünkü $S^1$ içinde $\theta + 1 = \theta$ olur. $\{ \theta \} \times [0, 1]$ doğru parçası bir spirale gider. İç çemberden dışarıya doğru açı büyür, dolayısıyla spiral sola döner. Dışarıdan gelirseniz yine sola dönersiniz: merkeze doğru yürürken açı azalır.

::: example ex:mcgs-winding (Burguyu hiçbir şey geri almaz)
Sürekli bir $f_s \colon A \to A$ dönüşümler ailesinin $f_0 = \mathrm{id}$ dönüşümünden $f_1 = T$ dönüşümüne götürdüğünü ve her $f_s$'nin bütün sınır noktalarını sabit bıraktığını varsayalım. $\{ 0 \} \times [0, 1]$ doğru parçasını izleyin. Bunun $f_s$ altındaki görüntüsü $(0, 0)$ noktasından $(0, 1)$ noktasına bir yoldur. Bu yol boyunca açı bir $n_s$ tam sayısı kadar büyür. Bu tam sayı $s$'ye sürekli olarak bağlıdır, dolayısıyla sabittir. Ama $n_0 = 0$ ve $n_1 = 1$ olur, bu bir çelişkidir.

Dış çemberin noktaları hareket edebilirse $f_s(\theta, t) = (\theta + st, t)$ ailesi burguyu geri alır.
:::

Aynı şekilde $T^k$'nin tam sayısı $k$'dir. Kısım 10.3'te bu tam sayının dairesel halka üzerinde her şeyi belirlediğini gösteririz. Kapalı bir yüzey üzerinde bir burguyu eğrilere yaptığı şeyden görürüz, bu yüzden önce eğrileri karşılaştırırız.

::: check chk:mcgs-opening
1. $T^{-1}$, dış çemberden gelen bir doğru parçasına ne yapar?
2. $(\theta, t) \mapsto (\theta + 3t^2, t)$ dönüşümüne hangi tam sayı karşılık gelir?
:::

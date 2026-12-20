---
title: Özet
source: content/G4-manifolds/11-frobenius/summary.md
source_hash: "9e126130"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Rankı $k$ olan bir distribüsyon, her noktanın yakınında bir yerel çatı ile verilen pürüzsüz bir $k$-düzlemler alanıdır (@def:frb-distribution). Sıfırı olmayan bir $1$-formun çekirdeği bir distribüsyondur ve çatısı @eq:frb-kernel-frame ile verilir. Doğru alanları, akış kutusu teoremi gereğince her zaman eğrilere teğettir, ama $\ker(dz - y \, dx)$ düzlemleri hiçbir yüzeye teğet değildir.
- Bir integral manifoldunun teğet düzlemleri $\mathcal{D}$'nin düzlemleridir (@def:frb-integral-manifold). İntegral manifoldları bütün noktalardan geçiyorsa $\mathcal{D}$ integrallenebilirdir (@def:frb-integrable), parantez altında kapalıysa involütiftir (@def:frb-involutive). İntegrallenebilir olan involütiftir (@thm:frb-integrable-involutive).
- $\ker\theta$, ancak ve ancak $\theta \wedge d\theta = 0$ ise involütiftir (@prop:frb-form-criterion). Bir kontak formda her noktada $\theta \wedge d\theta \ne 0$ olur (@def:frb-contact-form) ve $dz - y \, dx$ bir kontak formdur (@prop:frb-contact).
- Frobenius teoremi: involütif olmak, integrallenebilir olmak ve düz haritaların var olması birbirine denktir (@thm:frb-frobenius). İspat, akış kutusu teoreminden başlayan tümevarımla yapılır. Bir noktada bağımsız olan değişmeli alanlar koordinat alanlarıdır (@thm:frb-commuting-frame).
- İnvolütif bir distribüsyonun yaprakları bir yapraklanma oluşturur (@def:frb-foliation, @def:frb-leaf, @thm:frb-global-frobenius). Örnekler $0$ merkezli küreler (@prop:frb-spheres-foliation), simidin Kronecker doğruları (eğim irrasyonel ise yoğundur, @prop:frb-kronecker-leaves) ve dolu simidin Reeb yapraklanmasıdır (@eq:frb-reeb-form).
- Ancak ve ancak $f_y + f_u g = g_x + g_u f$ ise $u_x = f$, $u_y = g$ toplam denkleminin her noktadan geçen bir çözümü vardır (@prop:frb-total-equation). $u$ içermeyen $f$ ve $g$ için bu, kapalı bir $1$-formun yerel olarak tam olduğunu söyler.
- Bir arabanın düzlemleri sürüş ve direksiyon alanlarınca gerilir ve bunların parantezi yan harekettir (@eq:frb-sideways). Dört hareket arabayı yana doğru $t^2$ kadar kaydırır (@prop:frb-parking). Chow teoremi: parantezler teğet uzayı geriyorsa, $\mathcal{D}$'ye teğet eğriler herhangi iki noktayı birleştirir (@thm:frb-chow).
- Bilgisayarla, involütiflik kesin aritmetikte $\theta \wedge d\theta$ ile ya da $\det(X, Y, [X, Y])$ ile test edilir (@alg:frb-involutive) ve park boşluğu parantezle karşılaştırılır (@alg:frb-parking).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{D}$ | $M$ üzerinde bir distribüsyon; $p$ noktasındaki düzlemi $\mathcal{D}_p$'dir | @sec:frb-plane-fields |
| $\theta \wedge d\theta$ | bir $\ker\theta$ düzlem alanının involütifliğini test eden $3$-form | @sec:frb-involutive |

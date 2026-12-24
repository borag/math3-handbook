---
title: Polinom zaman ve P ile NP sınıfları
source: content/C9-cryptography/01-security-definitions/08-secd-link-d12.md
source_hash: "38c9400b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## D12'nin sınıfları {#sec:secd-link-classes link=D12}

Bu kısım, bölümü D12'nin P ve NP sınıflarına bağlar ve kitabın geri kalanı bu kısma dayanmaz. D12, bir karar problemine, onu bir algoritma [[polynomial-time|polinom zaman]]da çözdüğünde kolay der (@def:npc-class-p). D12'nin NP sınıfı, evet cevaplarının polinom zamanda kontrol edilebilen kısa sertifikaları olan problemleri içerir (@def:npc-class-np). Her iki kavram da adımları sabit bir hesaplama modelinde sayar. Alışılmış modeller birbirini polinom bir zaman kaybıyla simüle eder, bu yüzden @def:secd-efficient bu seçime bağlı değildir.

Kısa anahtarlı bir şifre her zaman NP ile karşılaşır. Anahtarlar $\lambda$ bitlik, mesajlar $2\lambda$ bitlik olsun. $c$ ve $m$ verildiğinde, $\mathrm{Dec}(k, c) = m$ olacak şekilde bir $k$ anahtarı var mıdır? Anahtar bir sertifikadır, bu yüzden soru NP'dedir. $\mathrm{P} = \mathrm{NP}$ ise bir saldırgan bu soruyu polinom zamanda cevaplar. Tek mesajlı oyunda saldırgan $m_0$ ile $m_1$'i düzgün dağılımla çeker ve $(c, m_0)$ için cevap evet ise $b' = 0$ cevabını verir. $b = 0$ dünyasında her zaman haklıdır. $b = 1$ dünyasında $m_0$, $c$'den bağımsızdır ve $2^\lambda$ anahtar $c$'nin şifresini çözerek $2^{2\lambda}$ mesajın en çok $2^\lambda$ tanesini verir. Bu yüzden saldırgan en çok $2^{-\lambda}$ olasılıkla yanılır. Avantajı en az $\frac12 (1 - 2^{-\lambda})$ olur. Bu türden bir şifrenin güvenli olduğunun bir ispatı, $\mathrm{P} \ne \mathrm{NP}$ olduğunu ispatlardı. Bu kitabın ispatlarının varsayımlardan başlamasının nedeni budur.

Tablo, D12'nin indirgemelerini (@def:npc-reduction) bu bölümün indirgemeleriyle karşılaştırır.

| | Polinom zamanlı indirgeme | Güvenlik indirgemesi |
| --- | --- | --- |
| nereden, nereye | bir karar probleminden bir başkasına | bir oyundan bir başkasına |
| ne kullanır | her girdide doğru olan bir çözücü | rastgele girdilerde avantajı olan bir saldırgan |
| ne doğru olmalıdır | her girdi için cevap | saldırganın gördüğü mesajların dağılımı |
| ne sayılır | polinom zaman | zaman ve avantaj kaybı |
| sonuç | en kötü durumda zor | oyunun dağılımı için ortalamada zor |

Bir şifre, [[np-complete|NP-tam]] bir problem üzerine kurulup o problemin zorluğundan yararlanabilir mi? Tablonun son satırı aradaki boşluğu gösterir. NP-zorluk, $\mathrm{P} \ne \mathrm{NP}$ ise hiçbir polinom zamanlı algoritmanın bütün girdilerde birden doğru olmadığını söyler. Bir algoritmanın girdilerin neredeyse hepsinde doğru olmasına ise izin verir. Bir anahtar rastgele bir girdidir, bu yüzden bir şifre ortalamada zor olan bir probleme ihtiyaç duyar.

::: example ex:secd-average-case (Ortalamada kolay olan NP-tam bir problem)
Bir çizgenin 3 renkli bir [[coloring|boyama]]sı olup olmadığına karar vermek NP-tamdır (@thm:ckl-colouring). 4000 köşeli bir çizge çekin; burada her ikili $1/2$ olasılıkla bir ayrıttır. Köşeleri dörderli 1000 gruba ayırın. Bir grubun altı ayrıtının hepsi $2^{-6}$ olasılıkla vardır ve o zaman 3 renkli bir boyama yoktur. Gruplar bağımsızdır, bu yüzden hiçbir grubun bu türden olmaması olasılığı $(63/64)^{1000} = 1.45 \cdot 10^{-7}$ olur. Her zaman hayır diyen bir algoritma, en çok bu olasılıkla yanılır, bunun dışında doğrudur ve çizgeye bakmaz.
:::

Demek ki kriptografi için zor bir problem, girdileri üzerinde bir dağılıma ihtiyaç duyar. Bir girdiyi çözümüyle birlikte çekmenin bir yoluna da ihtiyaç duyar, çünkü anahtarın sahibi çözümü elinde tutmalıdır. Bölüm 2'deki tek yönlü fonksiyonlarda her ikisi de vardır. Bazı problemler için en kötü durumdan ortalamaya giden bir indirgeme vardır. Bölüm 6 bunu sabit bir gruptaki logaritmalar için, Bölüm 10 ise kafesler için gösterir. NP-tam bir problem için böyle bir indirgeme bilinmemektedir.

::: check chk:secd-link-d12
1. Bu kısmın saldırganı $\mathrm{P} = \mathrm{NP}$ eşitliğini kullanır. Tek kullanımlık anahtar için nerede başarısız olur?
2. Birisi, bir şifreyi her anahtarda kırmanın NP-zor olduğunu ispatlıyor. Şifre neden yine de işe yaramaz olabilir?
3. $c$ ve $m$ hakkındaki soruda anahtar, @def:npc-class-np içindeki hangi parçanın rolünü oynar?
:::

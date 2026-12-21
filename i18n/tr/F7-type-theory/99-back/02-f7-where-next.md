---
title: Sonraki adım
source: content/F7-type-theory/99-back/02-f7-where-next.md
source_hash: "ed4c1579"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık λ-terimleri yazabilir, onları tipleyebilir ve tipli terimlerin sonsuz indirgemeleri olmadığını basit tipler için Tait yöntemiyle, F sistemi için Girard'ın indirgenebilirlik adaylarıyla ispatlayabilirsiniz. Bir ispatı programa, programı da ispata çevirebilir, bir sekuent türetiminden kesmeleri eleyebilir ve çok biçimli bir tipten bir bedava teorem okuyabilirsiniz. Bağımlı tipler için tip denetleyicileri kurdunuz, tümevarımsal tiplerin özyineleyicilerini yazdınız ve tümevarımsal yapılar hesabını Lean'in çekirdeğine kadar izlediniz. Lean'in neyi denetlediğini, neye güvendiğini ve tip teorisinin ne kadar güçlü olduğunu biliyorsunuz. Bu beceriler birkaç yol açar.

## F13 İspat Teorisi

Bölüm 4 ve 6 sezgici önerme mantığı için kesme elemesini ve F sisteminin normalleşmesini ispatladı, Bölüm 13 de teorilerin gücünü karşılaştırdı. F13, bir teorinin gücünü, iyi sıralı olduğunu ispatlayabildiği ordinallerle ve tam olduğunu ispatlayabildiği fonksiyonlarla ölçer. Peano aritmetiğinin tutarlılığı üzerine Gentzen teoremini, $\varepsilon_0$ ordinaline kadar kesme elemesiyle ispatlar. F3 ve F5 de gerekir.

## F11 Homotopi Tip Teorisi

Bölüm 11 bir eşitliğin ispatını bir yol olarak okudu ve univalence aksiyomunu ifade etti. F11 matematiği bu okuma üzerine kurar: tipler uzaylar gibi davranır, çember gibi yüksek tümevarımsal tipler kurucuları arasında yollar bulunan tiplerdir ve kürelerin homotopi grupları programlarla hesaplanır. Dönüm noktası Freudenthal süspansiyon teoremidir. G5 de gerekir.

## F24 Büyük Ölçekli Biçimselleştirme

Bölüm 12 Lean'in çekirdeğini ve bir teoremin kullandığı aksiyomları okudu. F24 öbür uçla ilgilenir: büyük bir biçimsel matematik projesinin nasıl tasarlandığı, planlandığı ve denetlendiği; başlıca örnek Mathlib'dir. A10 Homolojik Cebir de gerekir.

## F3 Kümeler Teorisi

Bölüm 10 ve 13'ün Bağlantı kısımları ZFC'yi, kümülatif hiyerarşiyi ve erişilemez kardinalleri andı; Bölüm 13 de bu kitabın tip teorilerini küme teorileri arasına yerleştirdi. F3 bunları aksiyomlardan geliştirir: ordinaller ve kardinaller, seçim aksiyomu ve kümülatif hiyerarşi; bu hiyerarşide erişilemez bir kardinaldeki basamak ZFC'nin bir modelidir. Son bölümü kümeleri Lean'de okur.

## F6 Kategori Teorisi

Bölüm 3, 5 ve 11'in Bağlantı kısımları Kartezyen kapalı kategorileri, doğal dönüşümleri ve kategorilerin denkliğini andı. F6 bunları bütünüyle geliştirir. Basit tipli λ-hesabı, Kartezyen kapalı bir kategorinin iç dilidir ve Bölüm 5'teki bedava teoremler doğal dönüşümlerdir. F6 üzerine kurulan F10 Topos Teorisi toposları, yani içinde kümelerle olduğu gibi akıl yürütebileceğiniz bir iç mantığı olan kategorileri inceler.

## F5 Hesaplanabilirlik

Bölüm 1'in Bağlantı kısmı λ-hesabını bir hesaplama modeli olarak andı. F5, λ-hesabının tam olarak kısmi özyinelemeli fonksiyonları hesapladığını ve bir λ-teriminin normal biçimi olup olmadığına karar veren hiçbir algoritma olmadığını ispatlar. Bu kitabın Bölüm 2'si, her zaman duran hiçbir tipli hesabın her hesaplanabilir fonksiyonu hesaplayamayacağının nedenini göstermişti.

## Başka kitaplar

Her bölümün sonundaki notlar, o bölümün konusunda daha ileri giden kitapları ve makaleleri anar. Girard, Lafont ve Taylor'ın kitabı Kesim II için kısa bir yardımcı kitaptır. Sørensen ve Urzyczyn'in kitabı Kesim I ve II'yi ve λ-küpünü daha ayrıntılı ele alır; Nederpelt ve Geuvers'in kitabı Kesim III'e yumuşak bir ikinci bakıştır. Barendregt'in kitabı tipsiz λ-hesabı için başvuru kaynağıdır. Pek çok yazarın 2013'te yazdığı homotopi tip teorisi kitabı F11'in temelidir.

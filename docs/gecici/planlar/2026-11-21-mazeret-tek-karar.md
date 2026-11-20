# Mazeret tek karar: tasarım planı

Durum: Faruk onayladı 2026-11-21; kararlar ADR 0028'e işlendi

Tarih: 2026-11-21 · Yazan: yazılım mimarı
İlgili: [[0028-merkezi-sinav-takvimi-oyss]] (Sürüm 2, M1–M12), [[0030-mazeret-gerekcesi-saklama-ve-imha]], [[0018-sinav-kurallari-denetleyicide]]

Kod gösterilmez (belge kuralı 2). Şema ve sözleşme taslakları tablo olarak verilir. Satır numaraları oksis-api `dev` çalışma kopyasından okundu (2026-11-21).

## 1. Bugünkü durum (koddan)

| Konu | Kod | Bulgu |
|---|---|---|
| Mazeret uçları | `Api/Controllers/V1/AttendanceController.cs:266-318` | Liste, ayrıntı, oluştur (multipart), `PUT excuses/{id}/decision` |
| Karar izni | `DecideExcuseCommand.cs:10` | `[RequirePermission("attendance.manage")]` |
| İdare oluşturursa | `CreateExcuseCommandHandler.cs:65-75`, `:157-164` | `attendance.manage` varsa `Source=Secretary`, kayıt aynı istekte Approved, `ExcuseApprovalApplier` çalışır |
| Karar tek yönlü | `AttendanceExcuse.cs:126-137` | Yalnız Pending'den karar verilir; **onayı geri alma ya da mazereti düzeltme komutu yok** |
| Onayın yoklamaya etkisi | `ExcuseApprovalApplier.cs:78-91` | Aralıktaki yalnız `Completed` oturumlar Excused/MedicalReport'a çevrilir; mazeret gün bazlıdır (ders saati alanı yok) |
| Olay | `ExcuseDecidedEvent.cs:7-12` | `SchoolId, ExcuseId, StudentPersonId, Decision, DecidedBy`; tarih aralığı taşımaz |
| Olay dağıtımı | `DomainEventInterceptor.cs:10-48`, `TransactionBehavior.cs:29` | Olaylar `SavedChangesAsync`'te, komutun ortam işlemi içinde yayımlanır. **Outbox kodda yok** (`OutboxMessage` aranınca çıkmıyor); `mimari-kurallar.md:172` "Sprint 3+" diyor |
| Modüller arası olay emsali | `CafeteriaSeedOnModuleEnabledHandler.cs:26`, `LockAssessmentsOnTermCloseHandler.cs` | Bir modül başka modülün domain olayını dinliyor |
| Exams'in Yoklama okuması | `Exams/Abstractions/IExamAttendanceReader.cs:16-38`, uygulaması `Attendance/Common/ExamAttendanceReader.cs:65-87` | Yalnız **Approved** mazeret döner, gün aralığı kesişimi |
| Talep oluşturma | `MakeupRequestCreator.cs:115-123` (tek açık kayıt), `:125-164` (onaylı mazeret varsa `AcceptAutomatically`) | Mevcut M1-B kendiliğinden kabul yolu |
| Olgu okuma | `MakeupIntake.cs:18-29` | Slot yoklaması Absent/Excused/MedicalReport + sınav gününü kapsayan onaylı mazeret |
| Hak sahibi türetme | `MakeupEligibilityBuilder.cs:53-120` | Satır yoklamadan doğar; `HasApprovedExcuse` var, bekleyen/reddedilen mazeret bilgisi yok |
| Tek açık kayıt dizini | `MakeupExamConfiguration.cs:78-81` | `ux_makeup_exams_open_student_exam`, süzgeç `status IN (1,2,4,5)`; Rejected ve Cancelled dışarıda |
| Kendiliğinden kabul | `MakeupExam.cs:195-207` | `AttendanceExcuseId` şart; mazeret kimliği yalnız `Create`'te verilir |
| Kabul bildirimi | `MakeupExamAcceptedNotificationHandler.cs:23-50` | Her kabul edilen kayıt için öğrenci + veliye ayrı bildirim |
| Mazeret kararı bildirimi | `ExcuseDecidedNotificationHandler.cs:28-31` | Mazeret başına veliye bir bildirim |

## 2. Yetki (soru 1)

| İzin | Roller (seed) | Kaynak |
|---|---|---|
| `attendance.manage` | SchoolAdmin (Okul Müdürü), VicePrincipal (ayna) | `RolePermissionSeedData.cs:60-64`, ayna `:5-27` |
| `exams.makeup.manage` | SchoolAdmin, VicePrincipal (ayna) | `RolePermissionSeedData.cs:97-100` |

İkisi de `AllPermissionIds()` dışında; SuperAdmin'de yok. Sekreterlik rolü seed'de yok (`CreateExcuseCommandHandler.cs:72-74` yorumu da bunu söylüyor). Okula özel rol ya da izin atama komutu da yok. **Bugün iki iznin rol kümesi birebir aynı.**

| Seçenek | Açıklama | Değerlendirme |
|---|---|---|
| A | Her onayda kendiliğinden açılış | Basit; "tek karar" ilkesine tam uyar. Risk: ileride `attendance.manage` alan bir rol dolaylı olarak sınav hakkı da verir |
| B | Yalnız karar veren `exams.makeup.manage` sahibiyse açılır; değilse kayıt açılmaz | Tek karar ilkesi kırılır: müdür aynı işi ikinci kez yapar |
| C | Her onayda açılır; karar veren `exams.makeup.manage` sahibi değilse kayıt Applied açılır ve müdür kuyruğuna düşer | Doğru ama bugün hiç çalışmayacak bir dal; test yükü getirir |

**Öneri: A** ve bir bekçi testi: "`attendance.manage` alan her rol `exams.makeup.manage` de alır". `MasterRoleSeedTests` emsali. Rol kümesi ayrıştığı gün test kırılır ve C seçeneği o gün yazılır.

## 3. Modül sınırı ve tetik (soru 2)

| Seçenek | Tenant | Bağımlılık | Göç maliyeti | Not |
|---|---|---|---|---|
| A. Süreç içi domain olayı, Exams'te dinleyici | Olaydaki `SchoolId` + açık okul yüklemi | Exams yalnız Domain olayını ve `IExamAttendanceReader`'ı bilir | Yok | Karar ile açılış aynı işlemde. Exams hata verirse onay da geri alınır |
| B. Outbox + Hangfire | Aynı | Gevşek | Yüksek: outbox tablosu, dağıtıcı, iş kaydı. Altyapı kodda yok | Bu iş için fazla |
| C. Okuma anında türetme (kayıt planlamada açılır) | — | — | Yok | Planlayıcı, denetim izi, bildirim ve M5 not kapısı `MakeupExam` satırı ister. **Elendi** |
| D. Attendance komutu Exams soyutlamasını çağırır | Aynı | Attendance → Exams bağımlılığı ters yönde | Yok | Yoklama komutu sınav kurallarını bilir hâle gelir. Elendi |

**Öneri: A ve gece uzlaştırması.**

- Yeni Exams iç servisi `MakeupAutoOpener.EnsureAsync(okul, öğrenci, tarih aralığı)` idempotenttir. Her (sınav, öğrenci) için var olan `MakeupRequestCreator` doğrulamalarından geçer.
- Uygunsuzluk (ders kapalı, sınav yerleşmemiş, şubede değil, dönem kapalı) istisna atmaz, **atlanır**. Yalnız veritabanı hatası yukarı çıkar. Böylece onayı yalnız gerçek arıza geri alır.

| Tetik | Dinlenen olay | Ne yapar |
|---|---|---|
| T1 Onay | `ExcuseDecidedEvent` (Approved) | Mazeret aralığındaki yerleşik sınavlarda yoklaması işaretli öğrenci için Ensure |
| T2 Sınav günü yoklaması sonradan | `AttendanceSubmittedEvent` (`SessionId`, `Date`, öğrenciler) | Oturum bir sınav slotuysa, onaylı mazereti o günü kapsayan ve işaretli öğrenciler için Ensure |
| T3 Yoklama düzeltmesi | `AttendanceAmendedEvent` (Old/NewStatus) | Present/Late → işaretli: Ensure. İşaretli → Present/Late: dayanak kalktı (§4) |
| T4 Gece uzlaştırması | `ExamDailySweepJob` adımı | Kapanmamış dönemde açık penceresi ya da mazeret haftası olan sınavlar için Ensure ve dayanak denetimi. Kaçan olayı ve sınav taşınmasını yakalar |

- **Tek açık kayıt:** Ensure açık ya da Held kaydı olan anahtarı atlar. NoShow'u atlar; M8 devamı elle açılır. Son güvence `ux_makeup_exams_open_student_exam` dizinidir; ihlal "zaten var" sayılır (`MakeupRequestCreator.cs:171-177` deseni).
- **Eski akıştan kalan Applied kayıt:** Ensure onu bulursa mazeret kimliğini bağlar ve `AcceptAutomatically` çağırır. Bunun için yeni entity metodu `LinkApprovedExcuse` gerekir; şema değişmez.
- **Geriye dönük doldurma:** Gerekli. Bugün onaylı mazereti olup kaydı açılmamış satırlar var; Altınay test verisinde 30 hak sahibi satırı. Doldurma T4 ile aynı kodu tek seferlik ve okul bazında koşar; önce kuru sayım raporu üretir. Kapsam için bkz. K4.
- **Tenant:** Dinleyiciler istek kapsamında çalışır; her sorguda `SchoolId == olay.SchoolId` açık yazılır (TB-140 deseni). T4 okul başına kapsam açar (mevcut süpürge deseni). `IgnoreQueryFilters` kullanılmaz.

## 4. Durum makinesi, geri alma, düzeltme (soru 3 ve 4)

**Yeni `MakeupExamStatus` değeri yok.** "Mazeret Bildirildi" okuma anında türetilir.

| Hak Sahipleri satır durumu | Türetme (öncelik sırasıyla) | Etiket |
|---|---|---|
| Kayıt var | Var olan `MakeupExam` durumu (Kabul, Planlı, Girdi, Girmedi, Reddedildi) | Var olan rozet |
| Pending mazeret günü kapsıyor | Kayıt yok ve bekleyen mazeret var | **Mazeret Bildirildi** (yeni) + "Karar ver" |
| Rejected mazeret günü kapsıyor | Kayıt yok, bekleyen yok, reddedilen var | Reddedildi |
| Approved ama kayıt yok | Geçiş anı ya da atlanmış uygunsuzluk | Kabul Edildi, "açılamadı" ipucuyla (§9 test) |
| Hiçbiri | — | Mazeret Girilmedi (`none`) |

| Olay | Kayıt Accepted (plansız) | Kayıt Scheduled | Held / NoShow |
|---|---|---|---|
| Yoklama Present/Late'e düzeltildi (T3) | `Cancel`, sabit sistem gerekçesi, denetim izi `AutoCancelled` | Dokunulmaz. Satırda türetilmiş `basisLost` uyarısı, müdüre bildirim | Dokunulmaz |
| Mazeret onayı geri alındı | Aynı. **Ancak bu komut Attendance'ta bugün yok** (K3) | Aynı | Dokunulmaz |
| Sınav başka güne taşındı | T4 eski bağı denetler, yeni günü Ensure eder | Uyarı | — |

Yalnız `DecidedAutomatically == true` ve `AttendanceExcuseId` dolu kayıtlar sistemce kapatılır. Elle kabul edilmiş kayıtlara sistem dokunmaz.

**Applied'ın akıbeti (soru 4):** Enum değeri kalır; sayısal değerler kalıcıdır ve eski satırlar var. Yeni akışta Applied doğmaz:

- Veli bildirimi Attendance'ta Pending bekler.
- İdare kaydı doğrudan Approved olur, ardından T1 çalışır.
- "Elle hak ver" (K2) karar vereni kayda yazar ve doğrudan Accepted açar.

`DecideMakeupRequest` ve karar kuyruğu yalnız eski Applied satırları için kalır; boşalınca kuyruk arayüzde gizlenir.

**Ek sınav türü:** Sınav günü pencerenin mazeret haftası aralığındaysa `TeacherCatchUp` seçilir ve `ExcuseEndsOn = mazeret.EndDate` yazılır. Mazeret bitişi mazeret haftasının sonunu geçiyorsa da `TeacherCatchUp` seçilir (öneri, K5). Diğer durumlarda `SchoolWeek`. `MakeupExcuseEndRules` ihlalinde kayıt yine açılır; `ExcuseEndsOn` boş kalır ve planlama bekler.

## 5. KVKK (soru 5)

| Konu | Karar önerisi |
|---|---|
| Gerekçenin yeri | Yalnız `AttendanceExcuse` (metin, tür, belge). Otomatik kayıtta `MakeupExam` yalnız `AttendanceExcuseId` tutar (M1); kategori ve not boştur (`MakeupRequestCreator.cs:148-154` zaten böyle) |
| M2 kategori | Yalnız "Elle hak ver" yolunda kalır, yani yoklama mazereti olmayan durumda. Etiket "Resmî görev" → "Okul izinli etkinlik" olur. Enum adı `OfficialDuty` değişmez; değişiklik yalnız i18n |
| Hak Sahipleri satırı | Satıra yalnız `excuse.id`, `state`, `startDate`, `endDate`, `source` gider. `type` (raporlu mu) yalnız `reasonVisible` iken gider (`MakeupEligibilityBuilder.ForViewer` ilkesi). Metin ve belge satıra hiç girmez |
| "Karar ver" diyaloğu | Gerekçe ve belge `GET attendance/excuses/{id}` ile ayrıca okunur; o uç `attendance.manage` ister. Buton yalnız iki izin birlikteyken görünür (M3). Asıl kapı sunucudadır |
| Gerekçe okuma izi | Diyalog açılınca `MakeupAuditEntry` "gerekçe okundu" izi yazılmaz; okuma Attendance ucundadır. Attendance'ta okuma izi yoksa bu açık kalır ve güvenlik denetimine sorulur |
| ADR 0030 etkisi | Otomatik açılış daha çok `MakeupExam → AttendanceExcuse` bağı üretir. 0030'daki "bağlı mazeret sınavı varken bekletilir" kuralı daha sık devreye girer; 2 katlık tavan sınırı korur. Sistem iptal gerekçesi sabit, kişisel olmayan metindir; ek temizlik gerekmez |
| Bildirim gövdesi | M11 korunur: ders adı dışında bilgi yok |

## 6. Gün ve saat (soru 6)

- Mazeret gün bazlıdır (`AttendanceExcuse.StartDate/EndDate`). Açılış ise **iki şartın birlikte** sağlanmasını ister: mazeret günü kapsar **ve** sınav slotunun yoklaması işaretlidir. Böylece sonuç ders saatine göre kesinleşir.
- Yarım gün: öğrenci sınav saatinde derse girdiyse (Present/Late) kayıt açılmaz; mazeret başka saatleri kapsıyor olsa da sonuç değişmez. Saat alanı eklemek gerekmez.
- Gün içi izin (`DailyLeave`, `FromPeriod`) bir `AttendanceExcuse` değildir ve otomatik açılış doğurmaz. O satır "Mazeret Girilmedi" görünür; devamsızlık mazereti olmadığından idare "Elle hak ver" yolunu kullanır (Faruk, 2026-11-21).
- Etkinlik toplu izni (`ActivityBulkExcusedEvent`) de mazeret değildir. Bu satırların yolu "Elle hak ver" ve "Okul izinli etkinlik" kategorisidir.

## 7. API sözleşmesi, şema, bildirim (soru 7)

| Uç | Değişiklik |
|---|---|
| `GET exams/makeup/eligible` | Satıra `excuse: { id, state: pending\|approved\|rejected, startDate, endDate, source, type? } \| null` ve `basisLost: bool` eklenir. Yalnız ekleme yapılır, kırıcı değildir |
| `PUT attendance/excuses/{id}/decision` | Aynen yeniden kullanılır; Hak Sahipleri de bunu çağırır |
| `POST attendance/excuses/decisions:bulk` (yeni) | Gövde: en çok 100 `excuseId`, `approve`, ortak `reason` (ret için zorunlu). Hedef bazlı kısmi başarı (`requests:bulk` deseni), izin `attendance.manage`. Arayüz aynı mazeretin birden çok satırını tek kimliğe indirir |
| `POST attendance/excuses` | İsteğe bağlı `channel` (mobil, kâğıt dilekçe, telefon, yüz yüze) ve `petitionDate`. Veliden gelirse yok sayılır, kanal "mobil" yazılır |
| `POST exams/makeup/requests` | Yalnız "Elle hak ver" yolunda kalır; yeni kayıt doğrudan Accepted (karar veren = çağıran) |
| `POST exams/makeup/requests:bulk` | Arayüz kullanmayı bırakır; uç bir sürüm sonra kaldırılır |

| Şema (migration) | Ayrıntı |
|---|---|
| `attendance_excuses.channel` | tinyint, null olabilir, eski satırlar null |
| `attendance_excuses.petition_date` | date, null olabilir |
| `makeup_exams` dizini | `(school_id, attendance_excuse_id)`, süzgeç `attendance_excuse_id IS NOT NULL`. T3 ve 0030 bekletme sorgusu için; varsa eklenmez |
| `MakeupAuditAction` | `AutoOpened`, `AutoCancelled` değerleri; int kolon, şema değişmez |

**Bildirim:** Yeni tür açılmaz.

- T1 ile açılan kayıtta `MakeupExamAcceptedEvent` bildirimi bastırılır; olaya `Origin = ExcuseApproval` eklenir. Veliye onay anında tek bildirim gider: var olan `ExcuseDecided`. Metnine genel bir cümle eklenir: "Kaçırılan sınavlar için mazeret sınavı tarihi ayrıca bildirilecek."
- Tarih belli olunca var olan planlama bildirimi gider.
- T2 ile sonradan açılan kayıtta da kabul bildirimi bastırılır; veli onayı zaten almıştır.
- `basisLost` için müdüre var olan yönetici türüyle bildirim gider; uygun tür yoksa uygulayıcı durur ve sorar.

## 8. Dilimler (soru 8)

Her dilim tek başına `dev`'e birleşebilir. Sıra: api-1 → api-2 → api-3 → web-1 → web-2. Mobil dilim yok: veli ekranı değişmez, yalnız bildirim metni değişir ve o da api-1'de.

| Dilim | Dal | Kapsam | Kabul ölçütü | Güvenlik denetimi |
|---|---|---|---|---|
| api-1 | `feature/mazeret-tek-karar-acilis` | `MakeupAutoOpener`, T1 dinleyicisi, eski Applied bağlama, tür kuralı, denetim izi, bildirim bastırma ve `ExcuseDecided` metni, rol bekçi testi | Veli mazereti onaylanınca işaretli her sınav için tek Accepted kayıt açılır. Ret kayıt açmaz. İkinci tetik ikinci kayıt açmaz. Uygunsuz sınav atlanır, onay geçer | **Evet** (sistem yazımı, tenant, karar verenin kayda yazılması) |
| api-2 | `feature/mazeret-tek-karar-uzlastirma` | T2, T3, T4, `basisLost`, tek seferlik doldurma (önce kuru sayım) | Onaydan sonra girilen sınav yoklaması kaydı açar. Present'e düzeltme plansız kaydı kapatır, planlıyı uyarıya çevirir. Gece işi idempotenttir. Doldurma sayımı raporlanır | **Evet** (Hangfire okul kapsamı, `IgnoreQueryFilters` yok) |
| api-3 | `feature/mazeret-tek-karar-sozlesme` | `eligible.excuse` ve `basisLost` alanları, `decisions:bulk`, `channel` ve `petitionDate` migration'ı, "Elle hak ver" yolunda doğrudan kabul | `type` alanı `reasonVisible` kapalıyken boş gelir. Toplu kararda kısmi başarı. Veli `channel` gönderemez | **Evet** (gerekçe sızıntısı, toplu uç) |
| web-1 | `feature/mazeret-tek-karar-web` | Hak Sahipleri durum rozetleri (Title Case, ui e2b074dc), satırdan "Karar ver" (mazeret ayrıntısı ve "devamsızlığa da işler" uyarısı), toplu karar çubuğu | Aynı karar Devamsızlık > Mazeret Talepleri'ne yansır ve tersi de geçerlidir. Toplu reddet ortak gerekçe ister | Hayır (kod incelemesi) |
| web-2 | `feature/mazeret-veli-adina-web` | "Talep Oluştur" ana butonu kalkar. ⋮ menüde "Veli adına kaydet" (mazeret formu, kanal, dilekçe tarihi, gün önceden dolu) ve "Elle hak ver" (kategori; "Okul izinli etkinlik" etiketi). Toplu talep diyaloğu kaldırılır | Veli adına kaydedilen mazeret anında Kabul Edildi görünür. Devamsızlık sekmesinde de kaynak "idare" görünür | Hayır |

**Test senaryoları (asgari):**

- api-1: onay → N sınav için N kayıt; ret → 0; aynı onay iki kez yayımlanır → 1; ders kapalı → atlanır ve onay geçer; eski Applied → Accepted ve bağlı; mazeret haftasındaki sınav → `TeacherCatchUp`; tenant: başka okulun olayı hiçbir şey yazmaz; bildirim: veliye yalnız `ExcuseDecided`.
- api-2: önce onay, sonra sınav günü yoklaması → kayıt; Absent → Present düzeltmesi (Accepted → Cancelled, Scheduled → `basisLost`); gece işi iki kez koşar → değişiklik yok; doldurma kuru sayımı yazmaz.
- api-3: `reasonVisible` kapalıyken `type` null; `decisions:bulk` içinde biri Pending, biri zaten karara bağlı → kısmi sonuç; veli gövdesinde `channel` yok sayılır.
- web-1, web-2: bileşen testleri, ardından `oksis-browser-verifier` ile Altınay verisinde uçtan uca tur.

## 9. Faruk'a kalan kararlar (soru 9)

| No | Soru | Önerilen varsayılan | Cevap |
|---|---|---|---|
| K1 | Otomatik açılış her onayda mı, yalnız `exams.makeup.manage` sahibi karar verince mi? | Her onayda + rol bekçi testi (§2 A) | **Cevap (Faruk, 2026-11-21):** Her onayda + rol bekçi testi (M20) |
| K2 | "Veli adına kaydet" nereye yazar? | `AttendanceExcuse` (Approved, kanal ve dilekçe tarihiyle); devamsızlık da mazeretli olur. Yoklama mazereti olmayan durum (okul izinli etkinlik, gün içi izin) için ⋮'da ayrıca "Elle hak ver" kalır (kategori, doğrudan kabul) | **Cevap (Faruk, 2026-11-21):** Onaylandı: "Veli adına kaydet" devamsızlık mazeretine onaylı yazar; devamsızlık mazereti olmayan istisna için ⋮ menüde kategoriyle "Elle hak ver" kalır |
| K3 | Mazeret onayını geri alma bugün yok. Bu işe dahil mi? | Dahil değil. Bu plan yalnız yoklama düzeltmesine tepki verir. Geri alma, yoklama kayıtlarını da geri çevirmesi gereken ayrı bir Attendance işidir; Exams tepkisi (§4) o gün hazırdır | **Cevap (Faruk, 2026-11-21):** Dahil değil; ayrı Yoklama işi |
| K4 | Geriye dönük doldurma kapsamı | Yalnız kapanmamış dönem. Önce kuru sayım raporu, sonra tek seferlik koşu. Eski akışta reddedilmiş kaydı olan anahtar doldurmada açılmaz | **Cevap (Faruk, 2026-11-21):** Yalnız kapanmamış dönem, önce kuru sayım |
| K5 | Mazeret bitişi mazeret haftasının sonunu geçerse tür ne olur? | `TeacherCatchUp` (öğrenci mazeret haftasına da yetişemez) | **Cevap (Faruk, 2026-11-21):** Mazeret haftasının sonunu aşarsa kayıt ek sınav (`TeacherCatchUp`) açılır |
| K6 | Eski akışta Reddedildi olan sınav için yeni mazeret onayı kayıt açar mı? | Olay anında (T1–T3) açar: yeni karar eskisinin yerine geçer. Doldurmada açmaz (K4) | **Cevap (Faruk, 2026-11-21):** Olay anında açar, doldurmada açmaz |

## 10. ADR 0028 eki taslağı (soru 10)

İşlendi: 0028'de Sürüm 2 karar tablosunun ardına "Tek karar (2026-11-21, Faruk onayı)" alt başlığıyla eklendi (Sürüm 3 açılmadı).

| No | Konu | Karar |
|---|---|---|
| M2 (güncelleme) | Gerekçe | Kategori yalnız yoklama mazereti olmayan "Elle hak ver" kaydında istenir. "Resmî görev" etiketi "Okul izinli etkinlik" olur |
| M13 | Tek karar | Devamsızlık mazeretinin kararı mazeret sınavının da kararıdır. Onay, mazeretin kapsadığı günlerde sınav saatinde yoklaması devamsız, izinli ya da raporlu olan öğrencinin her yerleşik sınavı için kendiliğinden kabul edilmiş kayıt açar. Ret kayıt açmaz. Karar iki ekrandan da verilebilir; tek kayıttır |
| M14 | Tetik | Exams, Yoklama'nın onay, yoklama gönderimi ve yoklama düzeltmesi olaylarını süreç içinde dinler. Açılış idempotenttir ve tek açık kayıt kuralına uyar; uygunsuz sınav atlanır. Gece uzlaştırması kaçanları tamamlar |
| M15 | Satır durumu | Hak sahibi satırındaki "Mazeret Girilmedi / Mazeret Bildirildi / Kabul Edildi / Reddedildi" okuma anında türetilir. Kalıcı yeni durum yoktur. Applied yeni akışta doğmaz, eski satırlar için kalır |
| M16 | Dayanak kalkarsa | Sistemce açılmış, henüz planlanmamış kayıt iptal edilir. Planlı kayda dokunulmaz, müdür uyarılır. Elle kabul edilmiş kayda sistem dokunmaz |
| M17 | Veli adına kayıt | Kâğıt dilekçe ya da telefonla gelen mazeret Yoklama'ya kanal ve dilekçe tarihiyle yazılır ve doğrudan onaylıdır |
| M18 | Tür | Kaçırılan sınav mazeret haftasındaysa ya da mazeret haftanın sonunu aşıyorsa ek sınav açılır. Diğer durumlarda okulun mazeret haftası |
| M19 | Bildirim | Onayda veliye tek bildirim gider (mazeret kararı); sınav başına kabul bildirimi gitmez. Tarih belli olunca planlama bildirimi gider |
| M20 | Yetki | Karar `attendance.manage` ile verilir. Bu izni alan her rol `exams.makeup.manage` de alır (bekçi test). Öğretmen karar vermez; kabul edileni gerekçesiz görür (M3) |

## 11. Geri alma maliyeti

- api-1 ve api-2: düşük. Dinleyiciler kaldırılınca eski davranışa dönülür; açılmış kayıtlar geçerli Accepted kayıtlar olarak kalır.
- api-3: orta. İki boş kolonlu migration geri alınabilir, ancak `channel` verisi kaybolur.
- Doldurma geri alınmaz. Gerekirse `AutoOpened` izli ve plansız kayıtlar tek tek iptal edilir.

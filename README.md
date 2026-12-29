Last updated: 2026-12-06

# مكتبة dynamodb_encryption_sdk للغة APL

مكتبة dynamodb_encryption_sdk للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dynamodb_encryption_sdk`.

## التثبيت

```
عمار مكتبة تحميل dynamodb_encryption_sdk
```

أو من داخل مشروعك:

```apl
استورد dynamodb_encryption_sdk
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dynamodb_encryption_sdk`، فلازم تكون متسطبة:

```
pip install dynamodb-encryption-sdk
```

## الكلمات اللي بتضيفها

**219 عنصراً عربياً** (الدوال: 202، الثوابت: 17).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دينامودب_ينكريبتيون_سدك_ترانسفورم_دب_إلى_قاموس` | `dynamodb_encryption_sdk.transform.ddb_to_dict` | دالة |
| `دينامودب_ينكريبتيون_سدك_ترانسفورم_قاموس_إلى_دب` | `dynamodb_encryption_sdk.transform.dict_to_ddb` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_جك_جك_اسم_لوكال_ديليجاتيد_مفتاح` | `dynamodb_encryption_sdk.delegated_keys.jce.JceNameLocalDelegatedKey` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_جك_جك_اسم_لوكال_ديليجاتيد_مفتاح_جينيرات` | `dynamodb_encryption_sdk.delegated_keys.jce.JceNameLocalDelegatedKey.generate` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_جينيرات` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.generate` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_ديكريبت` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.decrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_سيجن` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.sign` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_سيجنينج_الجوريثم` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.signing_algorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_فيريفي` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.verify` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_وراب` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.wrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_ونوراب` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.unwrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_ديليجاتيد_مفتاح_ينكريبت` | `dynamodb_encryption_sdk.delegated_keys.DelegatedKey.encrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_اتريبوت_اكتيونس` | `dynamodb_encryption_sdk.structures.AttributeActions` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_اتريبوت_اكتيونس_اكتيون` | `dynamodb_encryption_sdk.structures.AttributeActions.action` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_اتريبوت_اكتيونس_انسخ` | `dynamodb_encryption_sdk.structures.AttributeActions.copy` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_اتريبوت_اكتيونس_ضبط_فهرس_مفاتيح` | `dynamodb_encryption_sdk.structures.AttributeActions.set_index_keys` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_اتريبوت_اكتيونس_يحتوي_اكتيون` | `dynamodb_encryption_sdk.structures.AttributeActions.contains_action` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_تابل_فهرس` | `dynamodb_encryption_sdk.structures.TableIndex` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_تابل_فهرس_فروم_مفتاح_ستشيما` | `dynamodb_encryption_sdk.structures.TableIndex.from_key_schema` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_تابل_معلومات` | `dynamodb_encryption_sdk.structures.TableInfo` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_تابل_معلومات_بروتيكتيد_فهرس_مفاتيح` | `dynamodb_encryption_sdk.structures.TableInfo.protected_index_keys` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_تابل_معلومات_ريفريش_ينديكسيد_اتريبوتيس` | `dynamodb_encryption_sdk.structures.TableInfo.refresh_indexed_attributes` | دالة |
| `دينامودب_ينكريبتيون_سدك_ستروكتوريس_ينكريبتيون_كونتيكست` | `dynamodb_encryption_sdk.structures.EncryptionContext` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_اوس_كمس_كريبتوجرافيك_ماتيريالس_بروفيدير` | `dynamodb_encryption_sdk.material_providers.aws_kms.AwsKmsCryptographicMaterialsProvider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_اوس_كمس_كريبتوجرافيك_ماتيريالس_بروفيدير_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.aws_kms.AwsKmsCryptographicMaterialsProvider.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_اوس_كمس_كريبتوجرافيك_ماتيريالس_بروفيدير_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.aws_kms.AwsKmsCryptographicMaterialsProvider.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_مفتاح_معلومات` | `dynamodb_encryption_sdk.material_providers.aws_kms.KeyInfo` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_مفتاح_معلومات_فروم_ديسكريبتيون` | `dynamodb_encryption_sdk.material_providers.aws_kms.KeyInfo.from_description` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_مفتاح_معلومات_فروم_ماتيريال_ديسكريبتيون` | `dynamodb_encryption_sdk.material_providers.aws_kms.KeyInfo.from_material_description` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_هكدف_معلومات` | `dynamodb_encryption_sdk.material_providers.aws_kms.HkdfInfo` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_ينكريبتيون_كونتيكست_مفاتيح` | `dynamodb_encryption_sdk.material_providers.aws_kms.EncryptionContextKeys` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستاتيك_ستاتيك_كريبتوجرافيك_ماتيريالس_بروفيدير` | `dynamodb_encryption_sdk.material_providers.static.StaticCryptographicMaterialsProvider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستاتيك_ستاتيك_كريبتوجرافيك_ماتيريالس_بروفيدير_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.static.StaticCryptographicMaterialsProvider.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستاتيك_ستاتيك_كريبتوجرافيك_ماتيريالس_بروفيدير_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.static.StaticCryptographicMaterialsProvider.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور_أقصى_فيرسيون` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore.max_version` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور_بروفيدير` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore.provider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور_جديد_بروفيدير` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore.new_provider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور_جلب_ور_إنشاء_بروفيدير` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore.get_or_create_provider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_بروفيدير_ستور_فيرسيون_فروم_ماتيريال_ديسكريبتيون` | `dynamodb_encryption_sdk.material_providers.store.ProviderStore.version_from_material_description` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_أقصى_فيرسيون` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore.max_version` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_إنشاء_تابل` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore.create_table` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_اتريبوت_ناميس` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStoreAttributeNames` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_بروفيدير` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore.provider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_جلب_ور_إنشاء_بروفيدير` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore.get_or_create_provider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_فيرسيون_فروم_ماتيريال_ديسكريبتيون` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStore.version_from_material_description` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_ميتا_ستور_قيم` | `dynamodb_encryption_sdk.material_providers.store.meta.MetaStoreValues` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_كريبتوجرافيك_ماتيريالس_بروفيدير` | `dynamodb_encryption_sdk.material_providers.CryptographicMaterialsProvider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_كريبتوجرافيك_ماتيريالس_بروفيدير_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.CryptographicMaterialsProvider.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_كريبتوجرافيك_ماتيريالس_بروفيدير_ريفريش` | `dynamodb_encryption_sdk.material_providers.CryptographicMaterialsProvider.refresh` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_كريبتوجرافيك_ماتيريالس_بروفيدير_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.CryptographicMaterialsProvider.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_باسيك_ذاكرة_مؤقتة` | `dynamodb_encryption_sdk.material_providers.most_recent.BasicCache` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_باسيك_ذاكرة_مؤقتة_امسح` | `dynamodb_encryption_sdk.material_providers.most_recent.BasicCache.clear` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_باسيك_ذاكرة_مؤقتة_بوت` | `dynamodb_encryption_sdk.material_providers.most_recent.BasicCache.put` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_باسيك_ذاكرة_مؤقتة_جلب` | `dynamodb_encryption_sdk.material_providers.most_recent.BasicCache.get` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_باسيك_ذاكرة_مؤقتة_يفيكت` | `dynamodb_encryption_sdk.material_providers.most_recent.BasicCache.evict` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_كاتشينج_موست_ريسينت_بروفيدير` | `dynamodb_encryption_sdk.material_providers.most_recent.CachingMostRecentProvider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_كاتشينج_موست_ريسينت_بروفيدير_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.most_recent.CachingMostRecentProvider.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_كاتشينج_موست_ريسينت_بروفيدير_ريفريش` | `dynamodb_encryption_sdk.material_providers.most_recent.CachingMostRecentProvider.refresh` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_كاتشينج_موست_ريسينت_بروفيدير_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.most_recent.CachingMostRecentProvider.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_مدة_حياة_اكتيونس` | `dynamodb_encryption_sdk.material_providers.most_recent.TtlActions` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ورابيد_ورابيد_كريبتوجرافيك_ماتيريالس_بروفيدير` | `dynamodb_encryption_sdk.material_providers.wrapped.WrappedCryptographicMaterialsProvider` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ورابيد_ورابيد_كريبتوجرافيك_ماتيريالس_بروفيدير_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.wrapped.WrappedCryptographicMaterialsProvider.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ورابيد_ورابيد_كريبتوجرافيك_ماتيريالس_بروفيدير_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.material_providers.wrapped.WrappedCryptographicMaterialsProvider.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.materials.DecryptionMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_راو_راو_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.materials.raw.RawDecryptionMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_راو_راو_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.materials.raw.RawEncryptionMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_كريبتوجرافيك_ماتيريالس` | `dynamodb_encryption_sdk.materials.CryptographicMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_ورابيد_ورابيد_كريبتوجرافيك_ماتيريالس` | `dynamodb_encryption_sdk.materials.wrapped.WrappedCryptographicMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ماتيريالس_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.materials.EncryptionMaterials` | دالة |
| `دينامودب_ينكريبتيون_سدك_يدينتيفيرس_كريبتو_اكتيون` | `dynamodb_encryption_sdk.identifiers.CryptoAction` | دالة |
| `دينامودب_ينكريبتيون_سدك_يدينتيفيرس_مفتاح_ينكودينج_نوع` | `dynamodb_encryption_sdk.identifiers.KeyEncodingType` | دالة |
| `دينامودب_ينكريبتيون_سدك_يدينتيفيرس_ينكريبتيون_مفتاح_نوع` | `dynamodb_encryption_sdk.identifiers.EncryptionKeyType` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_اوس_كمس_ماتيريالس_بروفيدير_خطأ` | `dynamodb_encryption_sdk.exceptions.AwsKmsMaterialsProviderError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_بروفيدير_ستور_خطأ` | `dynamodb_encryption_sdk.exceptions.ProviderStoreError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_جك_ترانسفورماتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.JceTransformationError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ديسيرياليزاتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.DeserializationError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ديكريبتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.DecryptionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ديليجاتيد_مفتاح_خطأ` | `dynamodb_encryption_sdk.exceptions.DelegatedKeyError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ديليجاتيد_مفتاح_ديكريبتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.DelegatedKeyDecryptionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ديليجاتيد_مفتاح_ينكريبتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.DelegatedKeyEncryptionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_دينامودب_ينكريبتيون_سدك_خطأ` | `dynamodb_encryption_sdk.exceptions.DynamodbEncryptionSdkError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_سيجناتور_فيريفيكاتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.SignatureVerificationError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_سيجنينج_خطأ` | `dynamodb_encryption_sdk.exceptions.SigningError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_سيرياليزاتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.SerializationError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_فيرسيون_الريدي_يكسيستس_خطأ` | `dynamodb_encryption_sdk.exceptions.VersionAlreadyExistsError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_نو_كنون_فيرسيون_خطأ` | `dynamodb_encryption_sdk.exceptions.NoKnownVersionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ورابينج_خطأ` | `dynamodb_encryption_sdk.exceptions.WrappingError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ونكنون_ريجيون_خطأ` | `dynamodb_encryption_sdk.exceptions.UnknownRegionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ونورابينج_خطأ` | `dynamodb_encryption_sdk.exceptions.UnwrappingError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_ارجومينت_خطأ` | `dynamodb_encryption_sdk.exceptions.InvalidArgumentError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_الجوريثم_خطأ` | `dynamodb_encryption_sdk.exceptions.InvalidAlgorithmError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_فيرسيون_خطأ` | `dynamodb_encryption_sdk.exceptions.InvalidVersionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_ماتيريال_ديسكريبتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.InvalidMaterialDescriptionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينفاليد_ماتيريال_ديسكريبتيون_فيرسيون_خطأ` | `dynamodb_encryption_sdk.exceptions.InvalidMaterialDescriptionVersionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_يكسيبتيونس_ينكريبتيون_خطأ` | `dynamodb_encryption_sdk.exceptions.EncryptionError` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فاليداتورس_ديكتيوناري_فاليداتور` | `dynamodb_encryption_sdk.internal.validators.dictionary_validator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فاليداتورس_كالابل_فاليداتور` | `dynamodb_encryption_sdk.internal.validators.callable_validator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فاليداتورس_يتيرابل_فاليداتور` | `dynamodb_encryption_sdk.internal.validators.iterable_validator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_اتريبوت_ديسيرياليز_اتريبوت` | `dynamodb_encryption_sdk.internal.formatting.deserialize.attribute.deserialize_attribute` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديكود_بيت` | `dynamodb_encryption_sdk.internal.formatting.deserialize.decode_byte` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديكود_تاج` | `dynamodb_encryption_sdk.internal.formatting.deserialize.decode_tag` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديكود_طول` | `dynamodb_encryption_sdk.internal.formatting.deserialize.decode_length` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ديكود_قيمة` | `dynamodb_encryption_sdk.internal.formatting.deserialize.decode_value` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_ونباك_قيمة` | `dynamodb_encryption_sdk.internal.formatting.deserialize.unpack_value` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_اتريبوت_سيرياليز_اتريبوت` | `dynamodb_encryption_sdk.internal.formatting.serialize.attribute.serialize_attribute` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_ينكود_طول` | `dynamodb_encryption_sdk.internal.formatting.serialize.encode_length` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_ينكود_قيمة` | `dynamodb_encryption_sdk.internal.formatting.serialize.encode_value` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ماتيريال_ديسكريبتيون_ديسيرياليز` | `dynamodb_encryption_sdk.internal.formatting.material_description.deserialize` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ماتيريال_ديسكريبتيون_سيرياليز` | `dynamodb_encryption_sdk.internal.formatting.material_description.serialize` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_سيجن_عنصر` | `dynamodb_encryption_sdk.internal.crypto.authentication.sign_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_فيريفي_عنصر_سيجناتور` | `dynamodb_encryption_sdk.internal.crypto.authentication.verify_item_signature` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_اوثينتيكاتور` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaAuthenticator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_اوثينتيكاتور_حمّل_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaAuthenticator.load_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_اوثينتيكاتور_سيجن` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaAuthenticator.sign` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_اوثينتيكاتور_فاليدات_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaAuthenticator.validate_algorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_اوثينتيكاتور_فيريفي` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaAuthenticator.verify` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_سيجناتور` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaSignature` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_سيجناتور_حمّل_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaSignature.load_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_سيجناتور_سيجن` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaSignature.sign` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_سيجناتور_فاليدات_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaSignature.validate_algorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_سيجناتور_فيريفي` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaSignature.verify` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_ماك` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaMac` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_ماك_حمّل_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaMac.load_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_ماك_سيجن` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaMac.sign` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_ماك_فاليدات_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaMac.validate_algorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_جافا_ماك_فيريفي` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.JavaMac.verify` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_بلوك_حجم_بادينج` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.BlockSizePadding` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_بلوك_حجم_بادينج_بويلد` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.BlockSizePadding.build` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_اسيميتريك_ينكريبتيون_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaAsymmetricEncryptionAlgorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_اسيميتريك_ينكريبتيون_الجوريثم_حمّل_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaAsymmetricEncryptionAlgorithm.load_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_اسيميتريك_ينكريبتيون_الجوريثم_ديكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaAsymmetricEncryptionAlgorithm.decrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_اسيميتريك_ينكريبتيون_الجوريثم_ينكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaAsymmetricEncryptionAlgorithm.encrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_بادينج` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaPadding` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_بادينج_بويلد` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaPadding.build` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم_حمّل_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm.load_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم_ديكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm.decrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم_وراب` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm.wrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم_ونوراب` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm.unwrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_متماثل_ينكريبتيون_الجوريثم_ينكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaSymmetricEncryptionAlgorithm.encrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_نمط` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaMode` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_نمط_بويلد` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaMode.build` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_ينكريبتيون_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaEncryptionAlgorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_جافا_ينكريبتيون_الجوريثم_فاليدات_الجوريثم` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.JavaEncryptionAlgorithm.validate_algorithm` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_حمّل_رسا_مفتاح` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.load_rsa_key` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_سيمبل_بادينج` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.SimplePadding` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_سيمبل_بادينج_بويلد` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.SimplePadding.build` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_ويب_بادينج` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.OaepPadding` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_ويب_بادينج_بويلد` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.OaepPadding.build` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير_ديكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher.decrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير_فروم_ترانسفورماتيون` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher.from_transformation` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير_وراب` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher.wrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير_ونوراب` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher.unwrap` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_ينكريبتيون_جافا_سيفير_ينكريبت` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.encryption.JavaCipher.encrypt` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ديكريبت_اتريبوت` | `dynamodb_encryption_sdk.internal.crypto.encryption.decrypt_attribute` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_ينكريبتيون_ينكريبت_اتريبوت` | `dynamodb_encryption_sdk.internal.crypto.encryption.encrypt_attribute` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_نص_وبس_إلى_بايتات` | `dynamodb_encryption_sdk.internal.str_ops.to_bytes` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_نص_وبس_إلى_نص` | `dynamodb_encryption_sdk.internal.str_ops.to_str` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_تابل_معلومات_ذاكرة_مؤقتة` | `dynamodb_encryption_sdk.internal.utils.TableInfoCache` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_تابل_معلومات_ذاكرة_مؤقتة_تابل_معلومات` | `dynamodb_encryption_sdk.internal.utils.TableInfoCache.table_info` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ديكريبت_باتش_جلب_عنصر` | `dynamodb_encryption_sdk.internal.utils.decrypt_batch_get_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ديكريبت_جلب_عنصر` | `dynamodb_encryption_sdk.internal.utils.decrypt_get_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ديكريبت_قائمة_من_عناصر` | `dynamodb_encryption_sdk.internal.utils.decrypt_list_of_items` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ديكريبت_مولتي_جلب` | `dynamodb_encryption_sdk.internal.utils.decrypt_multi_get` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_فاليدات_جلب_ارجومينتس` | `dynamodb_encryption_sdk.internal.utils.validate_get_arguments` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_كريبتو_إعداد_فروم_تابل_معلومات` | `dynamodb_encryption_sdk.internal.utils.crypto_config_from_table_info` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_كريبتو_إعداد_فروم_ذاكرة_مؤقتة` | `dynamodb_encryption_sdk.internal.utils.crypto_config_from_cache` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_كريبتو_إعداد_فروم_كوارجس` | `dynamodb_encryption_sdk.internal.utils.crypto_config_from_kwargs` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ينكريبت_باتش_اكتب_عنصر` | `dynamodb_encryption_sdk.internal.utils.encrypt_batch_write_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_وتيلس_ينكريبت_بوت_عنصر` | `dynamodb_encryption_sdk.internal.utils.encrypt_put_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_تاج` | `dynamodb_encryption_sdk.internal.identifiers.Tag` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_تاج_قيم` | `dynamodb_encryption_sdk.internal.identifiers.TagValues` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_ريسيرفيد_اتريبوتيس` | `dynamodb_encryption_sdk.internal.identifiers.ReservedAttributes` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_سيجناتور_قيم` | `dynamodb_encryption_sdk.internal.identifiers.SignatureValues` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_ماتيريال_ديسكريبتيون_قيم` | `dynamodb_encryption_sdk.internal.identifiers.MaterialDescriptionValues` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_ماتيريال_ديسكريبتيون_مفاتيح` | `dynamodb_encryption_sdk.internal.identifiers.MaterialDescriptionKeys` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_مينيموم_مفتاح_سيزيس` | `dynamodb_encryption_sdk.internal.identifiers.MinimumKeySizes` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_تابل_ينكريبتيد_تابل` | `dynamodb_encryption_sdk.encrypted.table.EncryptedTable` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_تابل_ينكريبتيد_تابل_باتش_وريتير` | `dynamodb_encryption_sdk.encrypted.table.EncryptedTable.batch_writer` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_تابل_ينكريبتيد_تابل_حدّث_عنصر` | `dynamodb_encryption_sdk.encrypted.table.EncryptedTable.update_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_ريساورك_ينكريبتيد_تابليس_كوليكتيون_ماناجير` | `dynamodb_encryption_sdk.encrypted.resource.EncryptedTablesCollectionManager` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_ريساورك_ينكريبتيد_ريساورك` | `dynamodb_encryption_sdk.encrypted.resource.EncryptedResource` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_ريساورك_ينكريبتيد_ريساورك_تابل` | `dynamodb_encryption_sdk.encrypted.resource.EncryptedResource.Table` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_عنصر_ديكريبت_بيثون_عنصر` | `dynamodb_encryption_sdk.encrypted.item.decrypt_python_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_عنصر_ديكريبت_دينامودب_عنصر` | `dynamodb_encryption_sdk.encrypted.item.decrypt_dynamodb_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_عنصر_ينكريبت_بيثون_عنصر` | `dynamodb_encryption_sdk.encrypted.item.encrypt_python_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_عنصر_ينكريبت_دينامودب_عنصر` | `dynamodb_encryption_sdk.encrypted.item.encrypt_dynamodb_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كريبتو_إعداد` | `dynamodb_encryption_sdk.encrypted.CryptoConfig` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كريبتو_إعداد_انسخ` | `dynamodb_encryption_sdk.encrypted.CryptoConfig.copy` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كريبتو_إعداد_ديكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.encrypted.CryptoConfig.decryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كريبتو_إعداد_ويث_عنصر` | `dynamodb_encryption_sdk.encrypted.CryptoConfig.with_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كريبتو_إعداد_ينكريبتيون_ماتيريالس` | `dynamodb_encryption_sdk.encrypted.CryptoConfig.encryption_materials` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_باجيناتور` | `dynamodb_encryption_sdk.encrypted.client.EncryptedPaginator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_باجيناتور_باجينات` | `dynamodb_encryption_sdk.encrypted.client.EncryptedPaginator.paginate` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_باجيناتور_فاليدات_ديكريبت_ميثود` | `dynamodb_encryption_sdk.encrypted.client.EncryptedPaginator.validate_decrypt_method` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_كلينت` | `dynamodb_encryption_sdk.encrypted.client.EncryptedClient` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_كلينت_جلب_باجيناتور` | `dynamodb_encryption_sdk.encrypted.client.EncryptedClient.get_paginator` | دالة |
| `دينامودب_ينكريبتيون_سدك_ينكريبتيد_كلينت_ينكريبتيد_كلينت_حدّث_عنصر` | `dynamodb_encryption_sdk.encrypted.client.EncryptedClient.update_item` | دالة |
| `دينامودب_ينكريبتيون_سدك_ديليجاتيد_مفاتيح_جك_لوجير_NAME` | `dynamodb_encryption_sdk.delegated_keys.jce.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_TEXT_ينكودينج` | `dynamodb_encryption_sdk.material_providers.aws_kms.TEXT_ENCODING` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_USER_AGENT_سوفيكس` | `dynamodb_encryption_sdk.material_providers.aws_kms.USER_AGENT_SUFFIX` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_اوس_كمس_لوجير_NAME` | `dynamodb_encryption_sdk.material_providers.aws_kms.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_ستور_ميتا_لوجير_NAME` | `dynamodb_encryption_sdk.material_providers.store.meta.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ماتيريال_بروفيديرس_موست_ريسينت_لوجير_NAME` | `dynamodb_encryption_sdk.material_providers.most_recent.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_يدينتيفيرس_USER_AGENT_سوفيكس` | `dynamodb_encryption_sdk.identifiers.USER_AGENT_SUFFIX` | ثابت |
| `دينامودب_ينكريبتيون_سدك_يدينتيفيرس_لوجير_NAME` | `dynamodb_encryption_sdk.identifiers.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_اتريبوت_TEXT_ينكودينج` | `dynamodb_encryption_sdk.internal.formatting.deserialize.attribute.TEXT_ENCODING` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ديسيرياليز_اتريبوت_لوجير_NAME` | `dynamodb_encryption_sdk.internal.formatting.deserialize.attribute.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_سيرياليز_اتريبوت_لوجير_NAME` | `dynamodb_encryption_sdk.internal.formatting.serialize.attribute.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_فورماتينج_ماتيريال_ديسكريبتيون_لوجير_NAME` | `dynamodb_encryption_sdk.internal.formatting.material_description.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_اوثينتيكاتيون_TEXT_ينكودينج` | `dynamodb_encryption_sdk.internal.crypto.authentication.TEXT_ENCODING` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_اوثينتيكاتيون_لوجير_NAME` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.authentication.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_كريبتو_جك_بريدج_بريميتيفيس_لوجير_NAME` | `dynamodb_encryption_sdk.internal.crypto.jce_bridge.primitives.LOGGER_NAME` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_نص_وبس_TEXT_ينكودينج` | `dynamodb_encryption_sdk.internal.str_ops.TEXT_ENCODING` | ثابت |
| `دينامودب_ينكريبتيون_سدك_ينتيرنال_يدينتيفيرس_TEXT_ينكودينج` | `dynamodb_encryption_sdk.internal.identifiers.TEXT_ENCODING` | ثابت |

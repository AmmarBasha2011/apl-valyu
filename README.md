# مكتبة valyu للغة APL

مكتبة valyu للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `valyu`.

## التثبيت

```
عمار مكتبة تحميل valyu
```

أو من داخل مشروعك:

```apl
استورد valyu
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `valyu`، فلازم تكون متسطبة:

```
pip install valyu
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 196، الثوابت: 27).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فاليو_أنواع_انسوير_AI_وساج` | `valyu.types.answer.AIUsage` | دالة |
| `فاليو_أنواع_انسوير_انسوير_تدفق_مقطع` | `valyu.types.answer.AnswerStreamChunk` | دالة |
| `فاليو_أنواع_انسوير_انسوير_خطأ_ريسبونس` | `valyu.types.answer.AnswerErrorResponse` | دالة |
| `فاليو_أنواع_انسوير_انسوير_ريكويست` | `valyu.types.answer.AnswerRequest` | دالة |
| `فاليو_أنواع_انسوير_انسوير_سوكسيس_ريسبونس` | `valyu.types.answer.AnswerSuccessResponse` | دالة |
| `فاليو_أنواع_انسوير_سيرتش_ميتاداتا` | `valyu.types.answer.SearchMetadata` | دالة |
| `فاليو_أنواع_انسوير_سيرتش_نتيجة` | `valyu.types.answer.SearchResult` | دالة |
| `فاليو_أنواع_انسوير_كوست_بريكدون` | `valyu.types.answer.CostBreakdown` | دالة |
| `فاليو_أنواع_انسوير_يكستراكتيون_ميتاداتا` | `valyu.types.answer.ExtractionMetadata` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورسيس_ريسبونس` | `valyu.types.datasources.DatasourcesResponse` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورك` | `valyu.types.datasources.Datasource` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورك_بريسينج` | `valyu.types.datasources.DatasourcePricing` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورك_كاتيجوري` | `valyu.types.datasources.DatasourceCategory` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورك_كاتيجوريس_ريسبونس` | `valyu.types.datasources.DatasourceCategoriesResponse` | دالة |
| `فاليو_أنواع_داتاساورسيس_داتاساورك_كوفيراج` | `valyu.types.datasources.DatasourceCoverage` | دالة |
| `فاليو_أنواع_ديبريسيرتش_MCP_سيرفير_إعداد` | `valyu.types.deepresearch.MCPServerConfig` | دالة |
| `فاليو_أنواع_ديبريسيرتش_اليرت_يميل_إعداد` | `valyu.types.deepresearch.AlertEmailConfig` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_أضف_تاسكس_ريسبونس` | `valyu.types.deepresearch.BatchAddTasksResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_إنشاء_ريسبونس` | `valyu.types.deepresearch.BatchCreateResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_إنشاء_ريسبونس_تزامن_نمط_اند_موديل` | `valyu.types.deepresearch.BatchCreateResponse.sync_mode_and_model` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_باجيناتيون` | `valyu.types.deepresearch.BatchPagination` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_قائمة_عنصر` | `valyu.types.deepresearch.BatchTaskListItem` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_كريتيد` | `valyu.types.deepresearch.BatchTaskCreated` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_ينبوت` | `valyu.types.deepresearch.BatchTaskInput` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_ينبوت_قاموس` | `valyu.types.deepresearch.BatchTaskInput.dict` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_ينبوت_موديل_فرّغ` | `valyu.types.deepresearch.BatchTaskInput.model_dump` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسك_ينبوت_ينسور_كويري_ور_ينبوت` | `valyu.types.deepresearch.BatchTaskInput.ensure_query_or_input` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_تاسكس_قائمة_ريسبونس` | `valyu.types.deepresearch.BatchTasksListResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس` | `valyu.types.deepresearch.BatchStatus` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_ريسبونس` | `valyu.types.deepresearch.BatchStatusResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_قائمة_ريسبونس` | `valyu.types.deepresearch.BatchListResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_كانسيل_ريسبونس` | `valyu.types.deepresearch.BatchCancelResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_كاونتس` | `valyu.types.deepresearch.BatchCounts` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_وساج` | `valyu.types.deepresearch.BatchUsage` | دالة |
| `فاليو_أنواع_ديبريسيرتش_بروجريس` | `valyu.types.deepresearch.Progress` | دالة |
| `فاليو_أنواع_ديبريسيرتش_تشارت_بيانات_بوينت` | `valyu.types.deepresearch.ChartDataPoint` | دالة |
| `فاليو_أنواع_ديبريسيرتش_تشارت_بيانات_سيريس` | `valyu.types.deepresearch.ChartDataSeries` | دالة |
| `فاليو_أنواع_ديبريسيرتش_تول_إعداد` | `valyu.types.deepresearch.ToolConfig` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_إنشاء_ريسبونس` | `valyu.types.deepresearch.DeepResearchCreateResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_إنشاء_ريسبونس_فيل_نمط_فروم_ريسيرتش_نمط` | `valyu.types.deepresearch.DeepResearchCreateResponse.fill_mode_from_research_mode` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_احذف_ريسبونس` | `valyu.types.deepresearch.DeepResearchDeleteResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_باتش` | `valyu.types.deepresearch.DeepResearchBatch` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_باتش_تزامن_نمط_اند_موديل` | `valyu.types.deepresearch.DeepResearchBatch.sync_mode_and_model` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_تاسك_قائمة_عنصر` | `valyu.types.deepresearch.DeepResearchTaskListItem` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_توجل_بوبليك_ريسبونس` | `valyu.types.deepresearch.DeepResearchTogglePublicResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_تولس` | `valyu.types.deepresearch.DeepResearchTools` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_حدّث_ريسبونس` | `valyu.types.deepresearch.DeepResearchUpdateResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ريسبوند_ريسبونس` | `valyu.types.deepresearch.DeepResearchRespondResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ساورك` | `valyu.types.deepresearch.DeepResearchSource` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس` | `valyu.types.deepresearch.DeepResearchStatus` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_ريسبونس` | `valyu.types.deepresearch.DeepResearchStatusResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_ريسبونس_فيل_نمط_فروم_ريسيرتش_نمط` | `valyu.types.deepresearch.DeepResearchStatusResponse.fill_mode_from_research_mode` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_فوكوس_كانديدات` | `valyu.types.deepresearch.DeepResearchFocusCandidate` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_فيرسيون` | `valyu.types.deepresearch.DeepResearchVersion` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_فيرسيون_ريستور_ريسبونس` | `valyu.types.deepresearch.DeepResearchVersionRestoreResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_فيرسيون_قائمة_ريسبونس` | `valyu.types.deepresearch.DeepResearchVersionListResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_قائمة_ريسبونس` | `valyu.types.deepresearch.DeepResearchListResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_كانسيل_ريسبونس` | `valyu.types.deepresearch.DeepResearchCancelResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_كوست_بريكدون` | `valyu.types.deepresearch.DeepResearchCostBreakdown` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_كوست_ديتيل` | `valyu.types.deepresearch.DeepResearchCostDetail` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط` | `valyu.types.deepresearch.DeepResearchMode` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت` | `valyu.types.deepresearch.DeepResearchEdit` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_تارجيت` | `valyu.types.deepresearch.DeepResearchEditTarget` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_خطأ` | `valyu.types.deepresearch.DeepResearchEditError` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ديكلين` | `valyu.types.deepresearch.DeepResearchEditDecline` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ريسبونس` | `valyu.types.deepresearch.DeepResearchEditResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ريسبونس_فيل_خطأ_كود` | `valyu.types.deepresearch.DeepResearchEditResponse.fill_error_code` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ستاتوس` | `valyu.types.deepresearch.DeepResearchEditStatus` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_فوكوس` | `valyu.types.deepresearch.DeepResearchEditFocus` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_فوكوس_تشيك_وفسيتس` | `valyu.types.deepresearch.DeepResearchEditFocus.check_offsets` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_قائمة_ريسبونس` | `valyu.types.deepresearch.DeepResearchEditListResponse` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديليفيرابل` | `valyu.types.deepresearch.Deliverable` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ديليفيرابل_نتيجة` | `valyu.types.deepresearch.DeliverableResult` | دالة |
| `فاليو_أنواع_ديبريسيرتش_سيرتش_إعداد` | `valyu.types.deepresearch.SearchConfig` | دالة |
| `فاليو_أنواع_ديبريسيرتش_كوست_ديتيل_تول` | `valyu.types.deepresearch.CostDetailTool` | دالة |
| `فاليو_أنواع_ديبريسيرتش_كوست_ديتيل_داتاسيت` | `valyu.types.deepresearch.CostDetailDataset` | دالة |
| `فاليو_أنواع_ديبريسيرتش_كوفير_ارت` | `valyu.types.deepresearch.CoverArt` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ملف_اتاتشمينت` | `valyu.types.deepresearch.FileAttachment` | دالة |
| `فاليو_أنواع_ديبريسيرتش_هيتل_إعداد` | `valyu.types.deepresearch.HitlConfig` | دالة |
| `فاليو_أنواع_ديبريسيرتش_وساج` | `valyu.types.deepresearch.Usage` | دالة |
| `فاليو_أنواع_ديبريسيرتش_يماج_ميتاداتا` | `valyu.types.deepresearch.ImageMetadata` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون` | `valyu.types.deepresearch.Interaction` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_نوع` | `valyu.types.deepresearch.InteractionType` | دالة |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_هيستوري_ينتري` | `valyu.types.deepresearch.InteractionHistoryEntry` | دالة |
| `فاليو_أنواع_ريسبونس_ريسولتس_حسب_ساورك` | `valyu.types.response.ResultsBySource` | دالة |
| `فاليو_أنواع_ريسبونس_سيرتش_ريسبونس` | `valyu.types.response.SearchResponse` | دالة |
| `فاليو_أنواع_ريسبونس_سيرتش_نتيجة` | `valyu.types.response.SearchResult` | دالة |
| `فاليو_أنواع_كونتينتس_كونتينتس_جوب_إنشاء_ريسبونس` | `valyu.types.contents.ContentsJobCreateResponse` | دالة |
| `فاليو_أنواع_كونتينتس_كونتينتس_جوب_ستاتوس` | `valyu.types.contents.ContentsJobStatus` | دالة |
| `فاليو_أنواع_كونتينتس_كونتينتس_ريسبونس` | `valyu.types.contents.ContentsResponse` | دالة |
| `فاليو_أنواع_كونتينتس_كونتينتس_نتيجة_سوكسيس` | `valyu.types.contents.ContentsResultSuccess` | دالة |
| `فاليو_أنواع_كونتينتس_كونتينتس_نتيجة_فيليد` | `valyu.types.contents.ContentsResultFailed` | دالة |
| `فاليو_أنواع_معدل_حد_معدل_حد_ديتيل` | `valyu.types.rate_limit.RateLimitDetail` | دالة |
| `فاليو_أنواع_معدل_حد_معدل_حد_معلومات` | `valyu.types.rate_limit.RateLimitInfo` | دالة |
| `فاليو_أنواع_وارنينج_ريسبونس_وارنينج` | `valyu.types.warning.ResponseWarning` | دالة |
| `فاليو_أنواع_وركفلوس_ريسولفيد_وركفلو_تيمبلات` | `valyu.types.workflows.ResolvedWorkflowTemplate` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو` | `valyu.types.workflows.Workflow` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_احذف_ريسبونس` | `valyu.types.workflows.WorkflowDeleteResponse` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_بريفيو_ريسبونس` | `valyu.types.workflows.WorkflowPreviewResponse` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_تولس` | `valyu.types.workflows.WorkflowTools` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_ديليفيرابل` | `valyu.types.workflows.WorkflowDeliverable` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_ريسبونس` | `valyu.types.workflows.WorkflowResponse` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_شغّل_معلومات` | `valyu.types.workflows.WorkflowRunInfo` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_فاريابل` | `valyu.types.workflows.WorkflowVariable` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_فاريابل_فاليداتيون` | `valyu.types.workflows.WorkflowVariableValidation` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_فيرسيون_سوماري` | `valyu.types.workflows.WorkflowVersionSummary` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلو_فيرسيونس_ريسبونس` | `valyu.types.workflows.WorkflowVersionsResponse` | دالة |
| `فاليو_أنواع_وركفلوس_وركفلوس_قائمة_ريسبونس` | `valyu.types.workflows.WorkflowsListResponse` | دالة |
| `فاليو_ابي_فاليو` | `valyu.api.Valyu` | دالة |
| `فاليو_ابي_فاليو_أغلق` | `valyu.api.Valyu.close` | دالة |
| `فاليو_ابي_فاليو_انتظار_فور_كونتينتس_جوب` | `valyu.api.Valyu.wait_for_contents_job` | دالة |
| `فاليو_ابي_فاليو_انسوير` | `valyu.api.Valyu.answer` | دالة |
| `فاليو_ابي_فاليو_جلب_كونتينتس_جوب` | `valyu.api.Valyu.get_contents_job` | دالة |
| `فاليو_ابي_فاليو_داتاساورسيس` | `valyu.api.Valyu.datasources` | دالة |
| `فاليو_ابي_فاليو_داتاساورسيس_كاتيجوريس` | `valyu.api.Valyu.datasources_categories` | دالة |
| `فاليو_ابي_فاليو_سيرتش` | `valyu.api.Valyu.search` | دالة |
| `فاليو_ابي_فاليو_كونتينتس` | `valyu.api.Valyu.contents` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو` | `valyu.async_api.AsyncValyu` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو_اكلوس` | `valyu.async_api.AsyncValyu.aclose` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو_انتظار_فور_كونتينتس_جوب` | `valyu.async_api.AsyncValyu.wait_for_contents_job` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو_جلب_كونتينتس_جوب` | `valyu.async_api.AsyncValyu.get_contents_job` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو_سيرتش` | `valyu.async_api.AsyncValyu.search` | دالة |
| `فاليو_اسينك_ابي_اسينك_فاليو_كونتينتس` | `valyu.async_api.AsyncValyu.contents` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت` | `valyu.batch_client.BatchClient` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_أضف_تاسكس` | `valyu.batch_client.BatchClient.add_tasks` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_إنشاء` | `valyu.batch_client.BatchClient.create` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_إنشاء_اند_شغّل` | `valyu.batch_client.BatchClient.create_and_run` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_انتظار_فور_كومبليتيون` | `valyu.batch_client.BatchClient.wait_for_completion` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_ستاتوس` | `valyu.batch_client.BatchClient.status` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_قائمة` | `valyu.batch_client.BatchClient.list` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_قائمة_تاسكس` | `valyu.batch_client.BatchClient.list_tasks` | دالة |
| `فاليو_باتش_كلينت_باتش_كلينت_كانسيل` | `valyu.batch_client.BatchClient.cancel` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير` | `valyu.providers.anthropic.AnthropicProvider` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_بويلد_كونفيرساتيون` | `valyu.providers.anthropic.AnthropicProvider.build_conversation` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_جلب_تولس` | `valyu.providers.anthropic.AnthropicProvider.get_tools` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_هاندل_تول_كالس` | `valyu.providers.anthropic.AnthropicProvider.handle_tool_calls` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_وراب_تول` | `valyu.providers.anthropic.AnthropicProvider.wrap_tool` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_وراب_تولس` | `valyu.providers.anthropic.AnthropicProvider.wrap_tools` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_يكسيكوت_تول_استدعاء` | `valyu.providers.anthropic.AnthropicProvider.execute_tool_call` | دالة |
| `فاليو_بروفيديرس_انثروبيك_انثروبيك_بروفيدير_يكسيكوت_تول_كالس` | `valyu.providers.anthropic.AnthropicProvider.execute_tool_calls` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير` | `valyu.providers.openai.OpenAIProvider` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_بويلد_كونفيرساتيون` | `valyu.providers.openai.OpenAIProvider.build_conversation` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_جلب_تولس` | `valyu.providers.openai.OpenAIProvider.get_tools` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_هاندل_تول_كالس` | `valyu.providers.openai.OpenAIProvider.handle_tool_calls` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_وراب_تول` | `valyu.providers.openai.OpenAIProvider.wrap_tool` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_وراب_تولس` | `valyu.providers.openai.OpenAIProvider.wrap_tools` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_يكسيكوت_تول_استدعاء` | `valyu.providers.openai.OpenAIProvider.execute_tool_call` | دالة |
| `فاليو_بروفيديرس_وبيني_افتح_AI_بروفيدير_يكسيكوت_تول_كالس` | `valyu.providers.openai.OpenAIProvider.execute_tool_calls` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت` | `valyu.deepresearch_client.DeepResearchClient` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_إنشاء` | `valyu.deepresearch_client.DeepResearchClient.create` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ابروف_اوتلين` | `valyu.deepresearch_client.DeepResearchClient.approve_outline` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ابروف_بلان` | `valyu.deepresearch_client.DeepResearchClient.approve_plan` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_احذف` | `valyu.deepresearch_client.DeepResearchClient.delete` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_انتظار` | `valyu.deepresearch_client.DeepResearchClient.wait` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_انتظار_فور_يديت` | `valyu.deepresearch_client.DeepResearchClient.wait_for_edit` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_تدفق` | `valyu.deepresearch_client.DeepResearchClient.stream` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_توجل_بوبليك` | `valyu.deepresearch_client.DeepResearchClient.toggle_public` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_جلب_اسيتس` | `valyu.deepresearch_client.DeepResearchClient.get_assets` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_جلب_يديت` | `valyu.deepresearch_client.DeepResearchClient.get_edit` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_حدّث` | `valyu.deepresearch_client.DeepResearchClient.update` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ريسبوند` | `valyu.deepresearch_client.DeepResearchClient.respond` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ريسبوند_بلانينج_كويستيونس` | `valyu.deepresearch_client.DeepResearchClient.respond_planning_questions` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ريسبوند_ساورك_ريفيو` | `valyu.deepresearch_client.DeepResearchClient.respond_source_review` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ريستور_فيرسيون` | `valyu.deepresearch_client.DeepResearchClient.restore_version` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_ستاتوس` | `valyu.deepresearch_client.DeepResearchClient.status` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_قائمة` | `valyu.deepresearch_client.DeepResearchClient.list` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_قائمة_فيرسيونس` | `valyu.deepresearch_client.DeepResearchClient.list_versions` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_قائمة_يديتس` | `valyu.deepresearch_client.DeepResearchClient.list_edits` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_كانسيل` | `valyu.deepresearch_client.DeepResearchClient.cancel` | دالة |
| `فاليو_ديبريسيرتش_كلينت_ديب_ريسيرتش_كلينت_يديت` | `valyu.deepresearch_client.DeepResearchClient.edit` | دالة |
| `فاليو_فاليداتيون_جلب_ساورك_فورمات_يكسامبليس` | `valyu.validation.get_source_format_examples` | دالة |
| `فاليو_فاليداتيون_فاليدات_ساورسيس` | `valyu.validation.validate_sources` | دالة |
| `فاليو_فاليداتيون_فاليدات_ساورك` | `valyu.validation.validate_source` | دالة |
| `فاليو_فاليداتيون_فورمات_فاليداتيون_خطأ` | `valyu.validation.format_validation_error` | دالة |
| `فاليو_فاليداتيون_هل_فاليد_داتاسيت_اسم` | `valyu.validation.is_valid_dataset_name` | دالة |
| `فاليو_فاليداتيون_هل_فاليد_دومين` | `valyu.validation.is_valid_domain` | دالة |
| `فاليو_فاليداتيون_هل_فاليد_دومين_ويث_مسار` | `valyu.validation.is_valid_domain_with_path` | دالة |
| `فاليو_فاليداتيون_هل_فاليد_ورل_ويث_مسار` | `valyu.validation.is_valid_url_with_path` | دالة |
| `فاليو_كور_أنواع_تول` | `valyu.core.types.Tool` | دالة |
| `فاليو_كور_أنواع_تول_يكسيكوتيون_ريسبونس` | `valyu.core.types.ToolExecutionResponse` | دالة |
| `فاليو_كور_أنواع_موديفيرس` | `valyu.core.types.Modifiers` | دالة |
| `فاليو_كور_بروفيدير_أساس_بروفيدير` | `valyu.core.provider.BaseProvider` | دالة |
| `فاليو_كور_بروفيدير_أساس_بروفيدير_جلب_افيلابل_تولس` | `valyu.core.provider.BaseProvider.get_available_tools` | دالة |
| `فاليو_كور_بروفيدير_أساس_بروفيدير_وراب_تول` | `valyu.core.provider.BaseProvider.wrap_tool` | دالة |
| `فاليو_كور_بروفيدير_أساس_بروفيدير_وراب_تولس` | `valyu.core.provider.BaseProvider.wrap_tools` | دالة |
| `فاليو_كور_بروفيدير_أساس_بروفيدير_يكسيكوت_تول` | `valyu.core.provider.BaseProvider.execute_tool` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت` | `valyu.workflows_client.WorkflowsClient` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_إنشاء` | `valyu.workflows_client.WorkflowsClient.create` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_احذف` | `valyu.workflows_client.WorkflowsClient.delete` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_بريفيو` | `valyu.workflows_client.WorkflowsClient.preview` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_جلب` | `valyu.workflows_client.WorkflowsClient.get` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_حدّث` | `valyu.workflows_client.WorkflowsClient.update` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_فيرسيونس` | `valyu.workflows_client.WorkflowsClient.versions` | دالة |
| `فاليو_وركفلوس_كلينت_وركفلوس_كلينت_قائمة` | `valyu.workflows_client.WorkflowsClient.list` | دالة |
| `فاليو_ويبهوكس_فيريفي_كونتينتس_ويبهوك` | `valyu.webhooks.verify_contents_webhook` | دالة |
| `فاليو_يكسيبتيونس_معدل_حد_خطأ` | `valyu.exceptions.RateLimitError` | دالة |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_OPEN` | `valyu.types.deepresearch.BatchStatus.OPEN` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_بروسيسينج` | `valyu.types.deepresearch.BatchStatus.PROCESSING` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_كانسيليد` | `valyu.types.deepresearch.BatchStatus.CANCELLED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_كومبليتيد` | `valyu.types.deepresearch.BatchStatus.COMPLETED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_باتش_ستاتوس_كومبليتيد_WITH_يرورس` | `valyu.types.deepresearch.BatchStatus.COMPLETED_WITH_ERRORS` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_اويتينج_INPUT` | `valyu.types.deepresearch.DeepResearchStatus.AWAITING_INPUT` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_باوسيد` | `valyu.types.deepresearch.DeepResearchStatus.PAUSED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_رونينج` | `valyu.types.deepresearch.DeepResearchStatus.RUNNING` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_فيليد` | `valyu.types.deepresearch.DeepResearchStatus.FAILED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_كانسيليد` | `valyu.types.deepresearch.DeepResearchStatus.CANCELLED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_كومبليتيد` | `valyu.types.deepresearch.DeepResearchStatus.COMPLETED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_ستاتوس_كويويد` | `valyu.types.deepresearch.DeepResearchStatus.QUEUED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_FAST` | `valyu.types.deepresearch.DeepResearchMode.FAST` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_HEAVY` | `valyu.types.deepresearch.DeepResearchMode.HEAVY` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_LITE` | `valyu.types.deepresearch.DeepResearchMode.LITE` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_MAX` | `valyu.types.deepresearch.DeepResearchMode.MAX` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_ستاندارد` | `valyu.types.deepresearch.DeepResearchMode.STANDARD` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_نمط_ينستانت` | `valyu.types.deepresearch.DeepResearchMode.INSTANT` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ستاتوس_ابليد` | `valyu.types.deepresearch.DeepResearchEditStatus.APPLIED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ستاتوس_ديكلينيد` | `valyu.types.deepresearch.DeepResearchEditStatus.DECLINED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ستاتوس_رونينج` | `valyu.types.deepresearch.DeepResearchEditStatus.RUNNING` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ديب_ريسيرتش_يديت_ستاتوس_فيليد` | `valyu.types.deepresearch.DeepResearchEditStatus.FAILED` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_نوع_PLAN_ريفيو` | `valyu.types.deepresearch.InteractionType.PLAN_REVIEW` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_نوع_اوتلين_ريفيو` | `valyu.types.deepresearch.InteractionType.OUTLINE_REVIEW` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_نوع_بلانينج_كويستيونس` | `valyu.types.deepresearch.InteractionType.PLANNING_QUESTIONS` | ثابت |
| `فاليو_أنواع_ديبريسيرتش_ينتيراكتيون_نوع_ساورك_ريفيو` | `valyu.types.deepresearch.InteractionType.SOURCE_REVIEW` | ثابت |
| `فاليو_ديبريسيرتش_كلينت_MAX_ستراتيجي_ريبورت_فورمات_كومبينيد_طول` | `valyu.deepresearch_client.MAX_STRATEGY_REPORT_FORMAT_COMBINED_LENGTH` | ثابت |

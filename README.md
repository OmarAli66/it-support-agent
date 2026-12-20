# 🛠️ IT Support Agent (n8n + Ollama + Arabic LLM)

> نظام أتمتة دعم فني محلي بالكامل، يحلل التذاكر بالعربية ويصنفها ويوجهها تلقائياً.

## 🎯 ما يفعله المشروع

- يستقبل تذاكر الدعم عبر **Webhook**
- يحللها باستخدام **LLM عربي محلي** (Command R7B Arabic)
- يصنفها إلى: **عالية / متوسطة / منخفضة**
- **عالية** → تصعيد إلى مهندس بشري (HTTP Request)
- **متوسطة/منخفضة** → رد تلقائي بتشخيص منظم (JSON)

## 🏗️ المعمارية
![Architecture](31195130-bba2-43fb-aacf-dfdce31feda4.jpeg)

## 🛠️ التقنيات

| التقنية | الاستخدام |
|---|---|
| **n8n** | تنسيق سير العمل |
| **Ollama** | تشغيل LLM محلياً |
| **Command R7B Arabic** | نموذج عربي محلي |
| **Docker** | تشغيل n8n |
| **Kali Linux** | بيئة التشغيل |

## 🚀 طريقة التشغيل


```bash
# 1. شغّل Ollama
ollama pull command-r7b-arabic

# 2. شغّل n8n
docker run -d --name n8n -p 5678:5678 docker.n8n.io/n8nio/n8n

# 3. استورد workflow.json في n8n
# 4. أرسل تذكرة تجريبية
curl -X POST http://localhost:5678/webhook-test/support-ticket \
  -H "Content-Type: application/json" \
  -d '{"message": "الطابعة لا تعمل"}'
```

## ✅ النتائج

- استقبال وتصنيف تلقائي للتذاكر باللغة العربية
- ردود منظمة بصيغة JSON قابلة للبرمجة
- تصعيد التذاكر الحرجة تلقائياً
- خصوصية كاملة: البيانات لا تغادر الجهاز

## 📈 التطوير المستقبلي

- إضافة قاعدة معرفة (RAG) لتحسين دقة التشخيص
- تسجيل التذاكر في SQLite
- إشعارات Slack/Email

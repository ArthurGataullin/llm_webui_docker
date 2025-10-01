# LLM + WebUI (Ollama + Open-WebUI)

Проект для локального запуска LLM-модели с веб-интерфейсом.
Реализовано в Docker: сервер Ollama + интерфейс Open-WebUI.

---

## 🚀 Запуск

1. Установите Docker Desktop:
   [https://docs.docker.com/desktop/setup/install/mac-install/](https://docs.docker.com/desktop/setup/install/mac-install/)
2. Клонируйте проект и перейдите в папку:

   git clone https://github.com/<ВАШ_АККАУНТ>/llm-webui-docker.git
   cd llm-webui-docker
3. Запустите контейнеры:
   docker compose up -d
4. Скачайте модель (например, Gemma 3 1B):
   docker exec -it ollama ollama pull gemma3:1b
5. Проверить список моделей:
   docker exec -it ollama ollama list
6. Откройте в браузере:
   👉 [http://localhost:3000](http://localhost:3000)

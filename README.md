# Demo LangChain & LangGraph

Hai notebook demo xây AI agent bằng LangChain v1 và LangGraph.

| File | Nội dung |
|------|----------|
| [DemoLangChain.ipynb](DemoLangChain.ipynb) | Model, Agent, Tool, Memory, Streaming, Structured Output, Human-in-the-loop |
| [DemoLangGraph.ipynb](DemoLangGraph.ipynb) | State/Node/Edge, Conditional Edge, ToolNode, Checkpoint, Store, Interrupt, Streaming |

## Cài đặt

```bash
pip install langchain langchain-openai langgraph python-dotenv pydantic ipython
```

## Cấu hình

Sao chép `.env.example` thành `.env` rồi điền giá trị thật:

```
LLM_API_KEY=...
LLM_BASE_URL=...      # endpoint tương thích OpenAI
MODEL_NAME=...        # tuỳ chọn
```

`.env` đã được liệt kê trong `.gitignore`, **không commit file này**.

## Chạy

Mở notebook trong VS Code hoặc Jupyter và chạy các cell theo thứ tự từ trên xuống.

> Trước khi đẩy lên GitHub, hãy xoá output của notebook nếu có dữ liệu cá nhân.

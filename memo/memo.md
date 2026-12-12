# vibe-local のメモ

## 設定の優先度

設定の読み込みは class Config.load() にて行われる。  
設定の読み込みは以下の順で行われ、後段の読み込みによって前段の設定は上書きされる。  
すなわち、以下リストで上位にいるものほど優先度が低い設定箇所となる。  

1. コンフィグファイル（~/.config/vibe-local/config）  
2. 環境変数  
3. コマンドライン引数  

## システムプロンプトについて  

### 埋め込みのプロンプト  

_build_system_prompt() で作成されている。  
プロンプトの構成は、

- 固定で決められた役割の提示とルール、ツール使用の制限事項  
- 環境の提示  
- OS 毎の注意事項  

### グローバルファイル1  

次にファイルに記載の内容を読み込み結合する。  
ファイルは以下の順に読み込みが行われる。  

1. <configdir>/.vibe-coder.json
2. <configdir>/CLAUDE.md

これらの読み込みはそれぞれのファイルにおいて 4000 byte までという上限が設けられている。  
またツールコーリングが埋め込まれている場合にはそれらをプロンプトから削除し、プロンプトインジェクションを防ぐようになっているが、防御できるのはあからさまなものだけである。

## グローバルファイル2  

カレントディレクトリから親ディレクトリ方向へ .vibe-coder.json, CLAUDE.md を探し、同様に読み込みを行う。  
- 親ディレクトリ方向へは１０段階まで探索を行う。  
- 同一階層に .vibe-coder.json と CLAUDE.md の両方があった場合、１つのみが読み込みされる (.vibe-coder.json が優先)  
- ファイル記載内容のチェックに関してはグローバルファイル1 と同じ  


----

<font color="red">

# memo
</font>

## クラス一覧

vibe-coder は以下のクラスを持っている。  

### コンソール制御関係  

- C  
- ScrollRegion  
- InputMonitor  

### ツールコーリング関係  

- ToolResult  
- Tool(ABC)  
- BashTool  
- ReadTool  
- WriteTool  
- EditTool  
- GlobTool  
- GrepTool  
- WebFetchTool  
- WebSearchTool  
- NotebookEditTool  
- TaskCreateTool  
- TaskListTool  
- TaskGetTool
- TaskUpdateTool  
- AskUserQuestionTool  
- ToolRegistry  

### その他・未整理  

- Config
- OllamaClient  
- RAGEngine  
- Session  
- TUI  
- Agent  
- SubAgentTool  
- MCPClient  
- MCPTool  
- GitCheckpoint  
- AutoTestRunner  
- FileWatcher  
- MultiAgentCoordinator  
- ParallelAgentTool
- PermissionMgr  

## クラス詳細  

### Session クラス  

#### メソッド 


| 名称 | 概要 | 備考 |
|------|------|------|
| __init__ |  |  |
| set_client |  |  |
| _project_index_path |  |  |
| _load_project_index |  |  | 
| _save_project_index |  |  | 
| _cwd_hash |  |  | 
| get_project_session |  |  | 
| _estimate_tokens |  |  | 
| _enforce_max_messages |  |  | 
| _recalculate_tokens |  |  | 
| add_user_message |  |  | 
| add_system_note |  |  | 
| add_rag_context |  |  | 
| add_assistant_message |  |  | 
| _parse_image_marker |  |  | 
| add_tool_results |  |  | 
| get_token_estimate |  |  | 
| _summarize_old_messages |  |  | 
| compact_if_needed |  |  | 
| save |  |  | 
| load |  |  | 
| list_sessions |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 
|  |  |  | 


























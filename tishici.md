import React, { useState, useRef, useEffect } from 'react';
import { 
  PenTool, 
  Image as ImageIcon, 
  Library, 
  Settings, 
  Copy, 
  Check, 
  Upload, 
  Loader2, 
  Sparkles, 
  Terminal, 
  Plus, 
  User,
  Bot,
  Send,
  Trash2,
  Edit2,
  X,
  Paperclip,
  RefreshCw,
  ChevronDown,
  Menu
} from 'lucide-react';

// --- 初始提示词结构库 ---
const INITIAL_PROMPT_STRUCTURES = [
  {
    id: 'rtf',
    name: 'RTF 基础框架',
    category: '通用',
    description: '最经典的指令结构，适合大多数常规任务。',
    template: 'Role: [指定角色]\nTask: [具体任务]\nFormat: [输出格式要求]'
  },
  {
    id: 'create',
    name: 'CREATE 深度框架',
    category: '创作',
    description: '适合复杂的长文内容创作，给予最全上下文。',
    template: 'Context: [背景]\nRequest: [请求]\nExplanation: [解释]\nAction: [行动]\nTone: [语气]'
  },
  {
    id: 'mj_style',
    name: 'MJ 绘画结构',
    category: '设计',
    description: '标准 AI 绘画提示词结构，涵盖光影、细节。',
    template: '[主体], [环境], [光影], [风格], [视角] --ar 16:9'
  },
  {
    id: 'xhs',
    name: '小红书爆款',
    category: '社媒',
    description: '专注社交媒体的情绪价值与排版。',
    template: '【标题】\n【正文干货/情绪引入】\n【互动引导】\n#标签'
  }
];

// --- 核心通用 API 调用逻辑 (新增对多轮历史消息 Messages 的支持) ---
const callLLMAPI = async (messages, model, settings) => {
  let delay = 1000;
  for (let i = 0; i < 5; i++) {
    try {
      if (model.includes('gemini')) {
        // --- 原生 Gemini 请求逻辑 ---
        const apiKey = settings.key || ""; 
        const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`;
        
        // 构建 Gemini 的上下文数组
        const contents = messages.map(msg => {
          const parts = [{ text: msg.text }];
          if (msg.images && msg.images.length > 0) {
            msg.images.forEach(img => {
              parts.push({
                inlineData: { mimeType: img.mimeType, data: img.base64 }
              });
            });
          }
          return {
            role: msg.role === 'assistant' ? 'model' : 'user',
            parts: parts
          };
        });
        
        const response = await fetch(url, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ contents })
        });
        
        if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
        const data = await response.json();
        return data.candidates?.[0]?.content?.parts?.[0]?.text || "未生成有效内容";
      } else {
        // --- 兼容 OpenAI 格式的请求逻辑 (支持历史记录) ---
        if (!settings.key) throw new Error("API_KEY_MISSING");
        const baseUrl = settings.baseUrl.replace(/\/$/, '');
        const url = `${baseUrl}/chat/completions`;
        
        // 构建 OpenAI 的上下文数组
        const openaiMessages = messages.map(msg => {
          let content = msg.text;
          if (msg.images && msg.images.length > 0) {
            content = [{ type: "text", text: msg.text }];
            msg.images.forEach(img => {
              content.push({ 
                type: "image_url", 
                image_url: { url: `data:${img.mimeType};base64,${img.base64}` } 
              });
            });
          }
          return {
            role: msg.role,
            content: content
          };
        });

        const response = await fetch(url, {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            "Authorization": `Bearer ${settings.key}`
          },
          body: JSON.stringify({
            model: model,
            messages: openaiMessages
          })
        });

        if (!response.ok) {
          const errorData = await response.json().catch(() => ({}));
          throw new Error(errorData.error?.message || `HTTP error! status: ${response.status}`);
        }
        const data = await response.json();
        return data.choices?.[0]?.message?.content || "未生成有效内容";
      }
    } catch (e) {
      if (e.message === "API_KEY_MISSING") throw new Error("使用第三方模型请先在左侧「设置」中配置 API Key。");
      if (i === 4) throw e;
      await new Promise(r => setTimeout(r, delay));
      delay *= 2;
    }
  }
};

export default function App() {
  const [activeTab, setActiveTab] = useState('text-to-prompt');
  const [structures, setStructures] = useState(INITIAL_PROMPT_STRUCTURES);
  
  // --- 模型选择与配置状态 ---
  const [selectedModel, setSelectedModel] = useState('gemini-2.5-flash-preview-09-2025');
  const [apiSettings, setApiSettings] = useState({
    key: '',
    baseUrl: 'https://api.openai.com/v1'
  });
  
  // --- UI 控制状态 ---
  const [isSettingsOpen, setIsSettingsOpen] = useState(false);
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);
  const [chatSessionId, setChatSessionId] = useState(Date.now()); 

  const handleNewChat = () => {
    setChatSessionId(Date.now());
    setIsMobileMenuOpen(false);
  };

  const SidebarContent = () => (
    <>
      <div className="p-4 pt-8">
        <div className="flex items-center gap-2 px-2 mb-6">
          <div className="w-8 h-8 bg-[#007AFF] rounded-xl flex items-center justify-center shadow-sm">
            <Terminal size={18} className="text-white" />
          </div>
          <span className="font-semibold text-lg tracking-tight">PromptGen</span>
        </div>

        <button 
          onClick={handleNewChat}
          className="w-full flex items-center justify-center gap-2 px-4 py-2.5 bg-white border border-[#E5E5EA] rounded-xl hover:bg-gray-50 transition-colors shadow-sm text-sm font-medium text-[#007AFF] mb-6"
        >
          <Plus size={16} />
          开启新对话
        </button>
      </div>

      <nav className="flex-1 overflow-y-auto space-y-1 px-3 custom-scrollbar">
        <div className="px-3 py-1 text-[11px] font-semibold text-gray-400 uppercase tracking-wider mb-1">主要功能</div>
        <SidebarItem 
          icon={<PenTool size={18} />} 
          label="主题直出" 
          active={activeTab === 'text-to-prompt'} 
          onClick={() => { setActiveTab('text-to-prompt'); setIsMobileMenuOpen(false); }} 
        />
        <SidebarItem 
          icon={<ImageIcon size={18} />} 
          label="图片反推" 
          active={activeTab === 'image-to-prompt'} 
          onClick={() => { setActiveTab('image-to-prompt'); setIsMobileMenuOpen(false); }} 
        />
        <SidebarItem 
          icon={<Library size={18} />} 
          label="提示词库" 
          active={activeTab === 'library'} 
          onClick={() => { setActiveTab('library'); setIsMobileMenuOpen(false); }} 
        />
      </nav>

      <div className="p-4 mb-2">
        <div 
          onClick={() => { setIsSettingsOpen(true); setIsMobileMenuOpen(false); }}
          className="flex items-center gap-3 px-3 py-2.5 rounded-xl hover:bg-gray-200/50 transition-colors cursor-pointer text-sm font-medium"
        >
          <div className="w-8 h-8 bg-gradient-to-tr from-blue-500 to-purple-500 rounded-full flex items-center justify-center text-white shadow-sm">
            <User size={16} />
          </div>
          <div className="flex-1 truncate">大模型设置</div>
          <Settings size={16} className="text-gray-400" />
        </div>
      </div>
    </>
  );

  return (
    <div className="flex h-screen bg-white text-gray-900 font-sans antialiased selection:bg-blue-200">
      
      <aside className="w-[280px] bg-[#F2F2F7] border-r border-[#E5E5EA] flex-col hidden md:flex z-10">
        <SidebarContent />
      </aside>

      {isMobileMenuOpen && (
        <div className="fixed inset-0 z-50 flex md:hidden">
          <div className="fixed inset-0 bg-black/20 backdrop-blur-sm" onClick={() => setIsMobileMenuOpen(false)}></div>
          <aside className="relative w-[280px] h-full bg-[#F2F2F7] flex flex-col shadow-2xl animate-in slide-in-from-left duration-300">
            <SidebarContent />
          </aside>
        </div>
      )}
      
      <main className="flex-1 flex flex-col relative overflow-hidden bg-white">
        
        <header className="absolute top-0 w-full h-14 bg-white/80 backdrop-blur-md border-b border-[#E5E5EA] z-30 flex items-center justify-between px-4">
          <div className="flex items-center gap-3">
            <button 
              className="md:hidden text-gray-700 hover:text-gray-900 transition-colors p-1 rounded-md" 
              onClick={() => setIsMobileMenuOpen(true)}
            >
              <Menu size={22} />
            </button>
            <div className="hidden md:block font-semibold text-gray-900 tracking-tight">
              {activeTab === 'text-to-prompt' ? '主题直出' : activeTab === 'image-to-prompt' ? '图片反推' : '提示词库'}
            </div>
            <div className="md:hidden font-semibold text-gray-900 tracking-tight">
              PromptGen
            </div>
          </div>
          <ModelSelector selectedModel={selectedModel} setSelectedModel={setSelectedModel} />
        </header>

        {activeTab === 'text-to-prompt' && <TextChatView key={`text-${chatSessionId}`} structures={structures} selectedModel={selectedModel} apiSettings={apiSettings} />}
        {activeTab === 'image-to-prompt' && <ImageChatView key={`img-${chatSessionId}`} selectedModel={selectedModel} apiSettings={apiSettings} />}
        {activeTab === 'library' && <LibraryView structures={structures} setStructures={setStructures} />}
      </main>

      {isSettingsOpen && (
        <SettingsModal 
          settings={apiSettings} 
          setSettings={setApiSettings} 
          onClose={() => setIsSettingsOpen(false)} 
        />
      )}
    </div>
  );
}

// --- 模型选择器组件 ---
function ModelSelector({ selectedModel, setSelectedModel }) {
  return (
    <div className="relative inline-flex items-center">
      <select
        value={selectedModel}
        onChange={(e) => setSelectedModel(e.target.value)}
        className="appearance-none bg-[#F2F2F7] border border-[#E5E5EA] text-gray-700 py-1.5 pl-3 pr-8 rounded-full text-[13px] font-medium focus:outline-none focus:ring-2 focus:ring-blue-500/20 shadow-sm cursor-pointer"
      >
        <optgroup label="Google 原生支持">
          <option value="gemini-2.5-flash-preview-09-2025">Gemini 2.5 Flash</option>
        </optgroup>
        <optgroup label="千问 (Qwen)">
          <option value="qwen3.5-plus">qwen3.5-plus</option>
          <option value="qwen3-max-2026-01-23">qwen3-max-2026-01-23</option>
          <option value="qwen3-coder-next">qwen3-coder-next</option>
          <option value="qwen3-coder-plus">qwen3-coder-plus</option>
        </optgroup>
        <optgroup label="智谱 (GLM)">
          <option value="glm-5">glm-5</option>
          <option value="glm-4.7">glm-4.7</option>
        </optgroup>
        <optgroup label="Kimi">
          <option value="kimi-k2.5">kimi-k2.5</option>
        </optgroup>
        <optgroup label="MiniMax">
          <option value="MiniMax-M2.5">MiniMax-M2.5</option>
        </optgroup>
      </select>
      <ChevronDown size={14} className="absolute right-2.5 text-gray-500 pointer-events-none" />
    </div>
  );
}

// --- 设置弹窗组件 ---
function SettingsModal({ settings, setSettings, onClose }) {
  const [localSettings, setLocalSettings] = useState(settings);

  const handleSave = () => {
    setSettings(localSettings);
    onClose();
  };

  return (
    <div className="fixed inset-0 bg-black/20 backdrop-blur-sm z-50 flex items-center justify-center p-4">
      <div className="bg-white/90 backdrop-blur-xl border border-white/20 w-full max-w-md rounded-[24px] shadow-2xl overflow-hidden animate-in fade-in zoom-in duration-200">
        <div className="px-6 py-4 border-b border-gray-200/50 flex justify-between items-center">
           <h2 className="font-bold text-lg">大模型接口配置</h2>
           <button onClick={onClose} className="bg-gray-100 p-1.5 rounded-full text-gray-500 hover:bg-gray-200"><X size={18}/></button>
        </div>
        <div className="p-6 space-y-4">
           <div className="p-3 bg-blue-50 text-blue-600 rounded-xl text-xs leading-relaxed border border-blue-100 shadow-inner">
             默认调用原生 Gemini (内置密钥)。若切换至 千问、智谱、Kimi 等，请配置提供 OpenAI 兼容格式服务的 Base URL 与 Key。
           </div>
           <div className="space-y-1.5 text-left">
             <label className="text-[13px] font-medium text-gray-700">API Base URL</label>
             <input 
               value={localSettings.baseUrl} 
               onChange={e => setLocalSettings({...localSettings, baseUrl: e.target.value})} 
               placeholder="https://api.openai.com/v1" 
               className="w-full bg-white border border-gray-300 rounded-xl p-3 text-[15px] focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-sm" 
             />
           </div>
           <div className="space-y-1.5 text-left">
             <label className="text-[13px] font-medium text-gray-700">API Key</label>
             <input 
               type="password"
               value={localSettings.key} 
               onChange={e => setLocalSettings({...localSettings, key: e.target.value})} 
               placeholder="sk-..." 
               className="w-full bg-white border border-gray-300 rounded-xl p-3 text-[15px] focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-sm" 
             />
           </div>
           <button onClick={handleSave} className="w-full py-3.5 bg-[#007AFF] text-white font-semibold rounded-xl mt-6 hover:bg-blue-600 transition-colors shadow-sm">
             保存设置
           </button>
        </div>
      </div>
    </div>
  );
}

// --- 侧边栏菜单项 ---
function SidebarItem({ icon, label, active, onClick }) {
  return (
    <button 
      onClick={onClick}
      className={`w-full flex items-center gap-3 px-3 py-2.5 rounded-xl transition-all text-[14px] font-medium ${
        active 
          ? 'bg-white shadow-sm text-[#007AFF]' 
          : 'text-gray-600 hover:bg-[#E5E5EA]'
      }`}
    >
      {icon}
      <span className="truncate">{label}</span>
    </button>
  );
}

// --- 模块 1: 主题直出 (iMessage 风格 + 记忆能力 + 多图支持) ---
function TextChatView({ structures, selectedModel, apiSettings }) {
  const [topic, setTopic] = useState('');
  const [selectedId, setSelectedId] = useState(structures[0]?.id || '');
  const [isGenerating, setIsGenerating] = useState(false);
  const [chatItems, setChatItems] = useState([]);
  
  const [attachedImages, setAttachedImages] = useState([]);
  const fileInputRef = useRef(null);
  const scrollRef = useRef(null);

  useEffect(() => {
    if (scrollRef.current) {
      scrollRef.current.scrollTo({
        top: scrollRef.current.scrollHeight,
        behavior: 'smooth'
      });
    }
  }, [chatItems, attachedImages]);

  const processImages = (files) => {
    if (!files || files.length === 0) return;
    
    const newImages = [];
    let processedCount = 0;
    const filesArray = Array.from(files).filter(f => f.type.startsWith('image/'));

    if (filesArray.length === 0) return;

    filesArray.forEach(file => {
      const reader = new FileReader();
      reader.onloadend = () => {
        newImages.push({
          id: Math.random().toString(36).substr(2, 9),
          preview: URL.createObjectURL(file),
          base64: reader.result.split(',')[1],
          mimeType: file.type
        });
        processedCount++;
        if (processedCount === filesArray.length) {
          setAttachedImages(prev => [...prev, ...newImages]);
        }
      };
      reader.readAsDataURL(file);
    });
  };

  const handlePaste = (e) => {
    const items = e.clipboardData.items;
    const filesToProcess = [];
    for (let i = 0; i < items.length; i++) {
      if (items[i].type.indexOf('image') !== -1) {
        filesToProcess.push(items[i].getAsFile());
      }
    }
    if (filesToProcess.length > 0) {
      processImages(filesToProcess);
      e.preventDefault();
    }
  };

  const removeImage = (idToRemove) => {
    setAttachedImages(prev => prev.filter(img => img.id !== idToRemove));
  };

  const handleSend = async () => {
    if ((!topic.trim() && attachedImages.length === 0) || isGenerating) return;

    const structure = structures.find(s => s.id === selectedId);
    
    const currentTopic = topic;
    const currentImages = [...attachedImages];

    // 判断是否为首条消息，只有首条消息带上庞大的结构化系统提示，后续追问仅发送纯文本，避免抢占上下文
    const isFirstMessage = chatItems.length === 0;
    const apiPrompt = isFirstMessage 
      ? `你是一个专家级的提示词架构师。请根据主题：【${currentTopic || '无文本，请看图'}】，按照【${structure?.name}】结构：\n${structure?.template}\n\n生成一段专业、结构化且可直接使用的提示词。${currentImages.length > 0 ? `我已经提供了 ${currentImages.length} 张参考图片，请务必综合分析这些图片的视觉元素（主体、细节、风格）并融合到提示词中。` : ''}不要输出无关的解释。直接开始输出内容。`
      : currentTopic;

    const userMsg = { 
      role: 'user', 
      content: currentTopic, // UI 显示的内容
      apiPrompt: apiPrompt,  // 实际发送给 API 的底层 Prompt
      structure: isFirstMessage ? (structure?.name || '未知') : null, // 仅在首次生成时在 UI 提示使用的框架
      images: currentImages 
    };
    
    const newChatItems = [...chatItems, userMsg];
    setChatItems(newChatItems);
    
    setTopic('');
    setAttachedImages([]);
    setIsGenerating(true);

    const aiMsgId = Date.now();
    const newChatItemsWithLoading = [...newChatItems, { 
      role: 'assistant', 
      content: '', 
      displayContent: '', 
      id: aiMsgId, 
      isStreaming: false,
      loading: true 
    }];
    setChatItems(newChatItemsWithLoading);

    await requestLLM(aiMsgId, newChatItems);
  };

  const handleRegenerate = async (aiMsgId) => {
    if (isGenerating) return;
    
    const aiIndex = chatItems.findIndex(item => item.id === aiMsgId);
    const userMsg = chatItems[aiIndex - 1]; 
    if (!userMsg || userMsg.role !== 'user') return;

    setIsGenerating(true);
    setChatItems(prev => prev.map(item => 
      item.id === aiMsgId ? { ...item, content: '', displayContent: '', isStreaming: false, loading: true, error: false } : item
    ));

    // 截取直到被要求重新生成的那条用户输入（作为新的上下文记忆发送）
    const historyItems = chatItems.slice(0, aiIndex);
    await requestLLM(aiMsgId, historyItems);
  };

  const requestLLM = async (aiMsgId, historyItems) => {
    try {
      // 格式化上下文数组 (剔除 loading 和 error 的无效气泡)
      const validHistory = historyItems.filter(item => !item.error && !item.loading);
      const apiMessages = validHistory.map(item => ({
        role: item.role,
        text: item.role === 'user' ? item.apiPrompt : item.content,
        images: item.images || []
      }));
      
      const aiResponse = await callLLMAPI(apiMessages, selectedModel, apiSettings);
      simulateStreaming(aiMsgId, aiResponse);
    } catch (e) {
      setChatItems(prev => prev.map(item => 
        item.id === aiMsgId ? { ...item, content: e.message, displayContent: e.message, loading: false, error: true } : item
      ));
      setIsGenerating(false);
    }
  };

  const simulateStreaming = (id, fullText) => {
    let index = 0;
    const speed = 15;

    setChatItems(prev => prev.map(item => 
      item.id === id ? { ...item, loading: false, isStreaming: true } : item
    ));

    const timer = setInterval(() => {
      setChatItems(prev => prev.map(item => {
        if (item.id === id) {
          const nextIndex = index + Math.floor(Math.random() * 3) + 1;
          const newContent = fullText.slice(0, nextIndex);
          
          if (newContent.length >= fullText.length) {
            clearInterval(timer);
            setIsGenerating(false);
            return { ...item, content: fullText, displayContent: fullText, isStreaming: false };
          }
          
          index = nextIndex;
          return { ...item, content: fullText, displayContent: newContent };
        }
        return item;
      }));
    }, speed);
  };

  return (
    <div className="flex flex-col h-full relative bg-white">
      {/* 聊天消息流 */}
      <div ref={scrollRef} className="flex-1 overflow-y-auto custom-scrollbar pb-56 px-4 md:px-8 pt-16 md:pt-16">
        {chatItems.length === 0 ? (
          <div className="h-full flex flex-col items-center justify-center text-center max-w-2xl mx-auto pt-8">
            <div className="w-16 h-16 bg-[#F2F2F7] rounded-3xl flex items-center justify-center mb-6 shadow-sm">
              <Sparkles size={32} className="text-[#007AFF]" />
            </div>
            <h1 className="text-2xl font-bold mb-2 tracking-tight">欢迎使用 PromptGen</h1>
            <p className="text-gray-500 mb-8 text-sm">选择下方框架，生成后您可持续追问修改提示词，我会保留记忆。</p>
            
            <div className="grid grid-cols-1 md:grid-cols-2 gap-3 w-full text-left">
              {structures.map(s => (
                <div 
                  key={s.id} 
                  onClick={() => setSelectedId(s.id)} 
                  className={`p-4 rounded-2xl cursor-pointer transition-all border ${
                    selectedId === s.id 
                      ? 'bg-blue-50 border-blue-200 shadow-sm' 
                      : 'bg-white border-[#E5E5EA] hover:border-gray-300 hover:shadow-sm'
                  }`}
                >
                  <div className={`font-semibold mb-1 flex items-center gap-2 text-[15px] ${selectedId === s.id ? 'text-[#007AFF]' : 'text-gray-900'}`}>
                    {s.name}
                    {selectedId === s.id && <Check size={14} />}
                  </div>
                  <p className="text-gray-500 text-xs leading-relaxed">{s.description}</p>
                </div>
              ))}
            </div>
          </div>
        ) : (
          <div className="max-w-3xl mx-auto w-full py-4 flex flex-col gap-6">
            <div className="text-center text-xs text-gray-400 font-medium mb-4">今天 {new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</div>
            
            {chatItems.map((item, idx) => (
              <div key={idx} className={`w-full flex flex-col ${item.role === 'user' ? 'items-end' : 'items-start'}`}>
                
                {/* 气泡区域 */}
                <div className={`flex flex-col ${item.role === 'user' ? 'items-end' : 'items-start'} max-w-[85%] md:max-w-[75%]`}>
                  
                  {/* 用户信息展示：结构提示与图片墙 */}
                  {item.role === 'user' && (
                    <>
                      {item.structure && (
                        <div className="text-[11px] text-gray-400 font-medium mb-1.5 flex items-center gap-1.5 px-1">
                          <Terminal size={12} /> {item.structure}
                        </div>
                      )}
                      {item.images && item.images.length > 0 && (
                        <div className="mb-2 flex flex-wrap gap-2 justify-end">
                          {item.images.map(img => (
                            <img key={img.id} src={img.preview} alt="Upload" className="max-w-[150px] max-h-[150px] rounded-[16px] shadow-sm object-cover border border-[#E5E5EA]" />
                          ))}
                        </div>
                      )}
                    </>
                  )}

                  {/* 文本气泡 (iMessage Style) */}
                  {(item.content || item.loading) && (
                    <div className={`px-4 py-3 text-[15px] leading-relaxed shadow-sm break-words
                      ${item.role === 'user' 
                        ? 'bg-[#007AFF] text-white rounded-[22px] rounded-br-[6px]' 
                        : 'bg-[#F2F2F7] text-gray-900 rounded-[22px] rounded-bl-[6px]'}
                      ${item.error ? 'bg-red-50 text-red-600 border border-red-200' : ''}`}
                    >
                      {item.loading ? (
                        <div className="flex items-center gap-2 text-gray-500 text-sm">
                          <Loader2 className="animate-spin" size={16} /> 思考中...
                        </div>
                      ) : (
                        <>
                          {item.role === 'user' ? item.content : item.displayContent}
                          {item.isStreaming && <span className="inline-block w-2 h-4 ml-1 bg-[#007AFF] animate-pulse align-middle rounded-full"></span>}
                        </>
                      )}
                    </div>
                  )}

                  {/* AI 操作区 */}
                  {item.role === 'assistant' && !item.loading && !item.isStreaming && (
                    <div className="flex items-center gap-4 mt-2 px-2">
                      <CopyButton text={item.displayContent} />
                      <button 
                        onClick={() => handleRegenerate(item.id)}
                        disabled={isGenerating}
                        className="flex items-center gap-1 text-gray-400 hover:text-gray-700 transition-colors text-[12px] font-medium disabled:opacity-50"
                      >
                        <RefreshCw size={12} /> 重新生成
                      </button>
                    </div>
                  )}

                </div>
              </div>
            ))}
          </div>
        )}
      </div>

      {/* 底部浮动多图输入区 */}
      <div className="absolute bottom-0 left-0 w-full bg-white/80 backdrop-blur-xl border-t border-[#E5E5EA] pt-3 pb-6 px-4 md:px-8 z-20">
        <div className="max-w-3xl mx-auto flex flex-col gap-3">
          
          <div className="flex gap-2 overflow-x-auto no-scrollbar items-center pb-1">
            {structures.map(s => (
              <button
                key={s.id}
                onClick={() => setSelectedId(s.id)}
                className={`flex-shrink-0 px-4 py-1.5 rounded-full text-[13px] font-medium transition-colors border shadow-sm ${
                  selectedId === s.id 
                    ? 'bg-blue-50 border-blue-200 text-[#007AFF]' 
                    : 'bg-white border-[#E5E5EA] text-gray-600 hover:bg-gray-50'
                }`}
              >
                {s.name}
              </button>
            ))}
          </div>

          <div className="relative flex flex-col bg-white border border-[#E5E5EA] rounded-[24px] shadow-sm transition-all focus-within:border-gray-300 focus-within:shadow-md">
            
            {/* 多图横向预览区 */}
            {attachedImages.length > 0 && (
              <div className="px-4 pt-4 pb-1 flex gap-3 overflow-x-auto custom-scrollbar">
                {attachedImages.map(img => (
                  <div key={img.id} className="relative inline-block group/img flex-shrink-0">
                    <img src={img.preview} alt="Attached" className="h-16 w-16 rounded-xl border border-gray-200 object-cover shadow-sm" />
                    <button 
                      onClick={() => removeImage(img.id)} 
                      className="absolute -top-2 -right-2 bg-gray-400 hover:bg-red-500 text-white rounded-full p-1 opacity-0 group-hover/img:opacity-100 transition-all shadow-md"
                    >
                      <X size={12} strokeWidth={3} />
                    </button>
                  </div>
                ))}
              </div>
            )}

            <div className="flex items-end p-1.5">
              <button 
                onClick={() => fileInputRef.current?.click()}
                className="p-2.5 text-gray-400 hover:text-[#007AFF] transition-colors rounded-full"
                title="添加垫图 (支持多选)"
              >
                <Plus size={22} />
                <input 
                  type="file" 
                  multiple // 允许多选
                  ref={fileInputRef} 
                  onChange={(e) => {
                    processImages(e.target.files);
                    e.target.value = ''; 
                  }} 
                  className="hidden" 
                  accept="image/*" 
                />
              </button>

              <textarea
                value={topic}
                onChange={(e) => setTopic(e.target.value)}
                onPaste={handlePaste}
                onKeyDown={(e) => {
                  if (e.key === 'Enter' && !e.shiftKey) {
                    e.preventDefault();
                    handleSend();
                  }
                }}
                placeholder={chatItems.length > 0 ? "连续对话，如：帮我翻译成英文..." : `与 ${selectedModel} 对话 (支持图片)...`}
                className="w-full bg-transparent py-2.5 px-2 focus:outline-none text-[16px] resize-none max-h-[150px] overflow-y-auto leading-relaxed text-gray-900 placeholder-gray-400"
                rows={1}
              />
              
              <button
                onClick={handleSend}
                disabled={(!topic.trim() && attachedImages.length === 0) || isGenerating}
                className={`p-2 m-0.5 rounded-full flex-shrink-0 transition-all shadow-sm ${
                  (topic.trim() || attachedImages.length > 0) && !isGenerating 
                    ? 'bg-[#007AFF] text-white hover:bg-blue-600' 
                    : 'bg-[#F2F2F7] text-gray-400 cursor-not-allowed border border-[#E5E5EA]'
                }`}
              >
                {isGenerating ? <Loader2 size={18} className="animate-spin" /> : <Send size={18} className="translate-x-[1px]" />}
              </button>
            </div>
          </div>
          
        </div>
      </div>
    </div>
  );
}

// --- 模块 2: 图片反推 (iOS 风格 + 多图支持) ---
function ImageChatView({ selectedModel, apiSettings }) {
  const [attachedImages, setAttachedImages] = useState([]);
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [displayResult, setDisplayResult] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const fileInputRef = useRef(null);

  const processImages = (files) => {
    if (!files || files.length === 0) return;
    const newImages = [];
    let processedCount = 0;
    const filesArray = Array.from(files).filter(f => f.type.startsWith('image/'));

    if (filesArray.length === 0) return;

    filesArray.forEach(file => {
      const reader = new FileReader();
      reader.onloadend = () => {
        newImages.push({
          id: Math.random().toString(36).substr(2, 9),
          preview: URL.createObjectURL(file),
          base64: reader.result.split(',')[1],
          mimeType: file.type
        });
        processedCount++;
        if (processedCount === filesArray.length) {
          setAttachedImages(prev => [...prev, ...newImages]);
          setDisplayResult('');
        }
      };
      reader.readAsDataURL(file);
    });
  };

  const removeImage = (idToRemove) => {
    setAttachedImages(prev => prev.filter(img => img.id !== idToRemove));
  };

  const handleAnalyze = async () => {
    if (attachedImages.length === 0) return alert("请先上传图片！");
    setIsAnalyzing(true);
    setDisplayResult('');
    
    try {
      const promptText = "分析这些图片并生成精细的 AI 绘画提示词 (英文)。请综合它们的内容。";
      // 将单个消息打包成数组，复用底层逻辑
      const messages = [{ role: 'user', text: promptText, images: attachedImages }];
      const text = await callLLMAPI(messages, selectedModel, apiSettings);
      simulateTyping(text);
    } catch (e) {
      setDisplayResult(e.message);
    } finally {
      setIsAnalyzing(false);
    }
  };

  const simulateTyping = (text) => {
    setIsStreaming(true);
    let i = 0;
    const interval = setInterval(() => {
      setDisplayResult(text.slice(0, i));
      i += 2;
      if (i > text.length) {
        clearInterval(interval);
        setIsStreaming(false);
      }
    }, 15);
  };

  return (
    <div className="h-full flex flex-col items-center custom-scrollbar overflow-y-auto bg-[#F2F2F7] pb-20 pt-20 md:pt-16">
      <div className="w-full max-w-3xl px-4 py-8 md:py-12 space-y-6">
        
        <div className="text-center mb-8">
          <div className="w-16 h-16 bg-white rounded-[20px] flex items-center justify-center mx-auto mb-4 shadow-sm border border-gray-100">
            <ImageIcon className="text-[#007AFF]" size={32} />
          </div>
          <h1 className="text-2xl font-bold tracking-tight text-gray-900">视觉反推 (支持多图)</h1>
          <p className="text-gray-500 text-sm mt-2">上传一张或多张参考图，AI 将深层解析并转化为精准的绘画咒语</p>
        </div>
        
        {/* 多图横向网格/列表展示区 */}
        {attachedImages.length > 0 && (
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-4">
            {attachedImages.map(img => (
              <div key={img.id} className="relative aspect-square bg-white rounded-2xl border border-gray-200 overflow-hidden shadow-sm group">
                <img src={img.preview} className="w-full h-full object-cover" alt="Preview" />
                <button 
                  onClick={() => removeImage(img.id)}
                  className="absolute top-2 right-2 bg-black/50 hover:bg-red-500 text-white p-1.5 rounded-full opacity-0 group-hover:opacity-100 transition-all backdrop-blur-md"
                >
                  <X size={14} />
                </button>
              </div>
            ))}
            <div 
              onClick={() => fileInputRef.current.click()}
              className="aspect-square bg-white border-2 border-dashed border-[#C6C6C8] rounded-2xl flex flex-col items-center justify-center cursor-pointer hover:bg-gray-50 transition-all shadow-sm"
            >
              <Plus size={24} className="text-[#007AFF] mb-2" />
              <span className="text-xs text-gray-500 font-medium">继续添加</span>
            </div>
          </div>
        )}

        {/* 初始大面积上传区 */}
        {attachedImages.length === 0 && (
          <div 
            onClick={() => fileInputRef.current.click()}
            className="w-full aspect-video bg-white border-2 border-dashed border-[#C6C6C8] rounded-3xl flex flex-col items-center justify-center cursor-pointer hover:bg-gray-50 transition-all relative overflow-hidden group shadow-sm"
          >
            <div className="text-center text-gray-400">
              <Upload size={48} className="mx-auto mb-4 opacity-50 text-[#007AFF]" />
              <p className="font-medium text-gray-600">点击或拖拽多张图片上传</p>
              <p className="text-xs mt-1">支持批量选择 JPG, PNG, WEBP</p>
            </div>
          </div>
        )}
        
        <input 
          type="file" 
          multiple
          ref={fileInputRef} 
          onChange={(e) => {
            processImages(e.target.files);
            e.target.value = '';
          }} 
          className="hidden" 
          accept="image/*" 
        />

        {attachedImages.length > 0 && (
          <button 
            onClick={handleAnalyze} 
            disabled={isAnalyzing || isStreaming}
            className="w-full py-3.5 bg-[#007AFF] hover:bg-blue-600 disabled:bg-gray-300 disabled:text-gray-500 text-white rounded-2xl font-semibold transition-all flex items-center justify-center gap-2 shadow-sm"
          >
            {isAnalyzing ? <Loader2 size={20} className="animate-spin"/> : <Sparkles size={20}/>}
            {isAnalyzing ? '正在深度解析图像...' : `开始反推 (${attachedImages.length}张图)`}
          </button>
        )}

        {displayResult && (
          <div className="bg-white border border-[#E5E5EA] rounded-3xl p-6 shadow-sm relative">
            <div className="flex items-center gap-2 mb-4 pb-4 border-b border-[#F2F2F7]">
              <div className="w-8 h-8 bg-[#E5E5EA] rounded-full flex items-center justify-center"><Bot size={18} className="text-gray-600" /></div>
              <span className="text-sm font-semibold text-gray-900">联合解析结果</span>
            </div>
            <div className={`text-[15px] leading-relaxed whitespace-pre-wrap font-mono ${displayResult.includes('HTTP error') || displayResult.includes('API_KEY_MISSING') ? 'text-red-500' : 'text-gray-800'}`}>
              {displayResult}
              {isStreaming && <span className="inline-block w-2 h-4 ml-1 bg-[#007AFF] animate-pulse rounded-full"></span>}
            </div>
            {!isStreaming && !displayResult.includes('HTTP error') && !displayResult.includes('API_KEY_MISSING') && (
              <div className="mt-6 flex justify-end gap-3">
                <button 
                  onClick={handleAnalyze} 
                  disabled={isAnalyzing}
                  className="flex items-center gap-1.5 px-3 py-1.5 bg-[#F2F2F7] text-gray-600 hover:bg-[#E5E5EA] transition-colors text-[13px] font-medium rounded-lg disabled:opacity-50"
                >
                  <RefreshCw size={14} /> 重试
                </button>
                <div className="px-3 py-1.5 bg-[#F2F2F7] rounded-lg hover:bg-[#E5E5EA] transition-colors cursor-pointer">
                  <CopyButton text={displayResult} />
                </div>
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
}

// --- 模块 3: 结构库 (iOS 卡片风格) ---
function LibraryView({ structures, setStructures }) {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [editing, setEditing] = useState(null);

  const handleSave = (data) => {
    if (editing) {
      setStructures(prev => prev.map(s => s.id === editing.id ? { ...data, id: editing.id } : s));
    } else {
      setStructures(prev => [...prev, { ...data, id: Date.now().toString() }]);
    }
    setIsModalOpen(false);
  };

  return (
    <div className="h-full flex flex-col items-center custom-scrollbar overflow-y-auto bg-[#F2F2F7] pb-20 pt-16 md:pt-16">
      <div className="w-full max-w-5xl px-4 py-8 md:py-8">
        <div className="flex justify-between items-end mb-8">
          <div>
            <h1 className="text-3xl font-bold tracking-tight text-gray-900">框架库</h1>
            <p className="text-sm text-gray-500 mt-2">预设指令逻辑，让生成更加精准</p>
          </div>
          <button 
            onClick={() => { setEditing(null); setIsModalOpen(true); }}
            className="bg-[#007AFF] text-white px-4 py-2 rounded-full text-[14px] font-medium hover:bg-blue-600 transition-colors flex items-center gap-1 shadow-sm"
          >
            <Plus size={16}/> 新增
          </button>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
          {structures.map(s => (
            <div key={s.id} className="bg-white border border-[#E5E5EA] rounded-[24px] p-5 shadow-sm hover:shadow-md transition-all group flex flex-col">
              <div className="flex justify-between items-start mb-3">
                <span className="text-[11px] px-2.5 py-1 bg-blue-50 text-[#007AFF] rounded-md font-semibold tracking-wide">{s.category}</span>
                <div className="flex gap-1.5 opacity-0 group-hover:opacity-100 transition-opacity">
                   <button onClick={() => { setEditing(s); setIsModalOpen(true); }} className="p-1.5 text-gray-400 hover:text-[#007AFF] hover:bg-gray-50 rounded-lg"><Edit2 size={16}/></button>
                   <button onClick={() => setStructures(p => p.filter(i=>i.id!==s.id))} className="p-1.5 text-gray-400 hover:text-red-500 hover:bg-red-50 rounded-lg"><Trash2 size={16}/></button>
                </div>
              </div>
              <h3 className="font-bold text-gray-900 mb-1 text-lg">{s.name}</h3>
              <p className="text-[13px] text-gray-500 mb-4 flex-1">{s.description}</p>
              <div className="bg-[#F2F2F7] rounded-xl p-3 font-mono text-[12px] text-gray-600 overflow-hidden line-clamp-3">
                {s.template}
              </div>
            </div>
          ))}
        </div>
      </div>

      {isModalOpen && (
        <div className="fixed inset-0 bg-black/20 backdrop-blur-sm z-50 flex items-center justify-center p-4">
          <div className="bg-white/90 backdrop-blur-xl border border-white/20 w-full max-w-md rounded-[24px] shadow-2xl overflow-hidden animate-in fade-in zoom-in duration-200">
             <div className="px-6 py-4 border-b border-gray-200/50 flex justify-between items-center">
                <h2 className="font-bold text-lg">{editing ? '编辑框架' : '新增框架'}</h2>
                <button onClick={() => setIsModalOpen(false)} className="bg-gray-100 p-1.5 rounded-full text-gray-500 hover:bg-gray-200"><X size={18}/></button>
             </div>
             <form className="p-6 space-y-4" onSubmit={(e) => {
               e.preventDefault();
               const formData = new FormData(e.target);
               handleSave(Object.fromEntries(formData));
             }}>
                <div className="space-y-1.5 text-left">
                  <label className="text-[13px] font-medium text-gray-700">框架名称</label>
                  <input name="name" defaultValue={editing?.name} placeholder="如：学术润色" className="w-full bg-white border border-gray-300 rounded-xl p-3 text-[15px] focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-sm" required />
                </div>
                <div className="space-y-1.5 text-left">
                  <label className="text-[13px] font-medium text-gray-700">分类标签</label>
                  <input name="category" defaultValue={editing?.category} placeholder="如：学术" className="w-full bg-white border border-gray-300 rounded-xl p-3 text-[15px] focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-sm" />
                </div>
                <div className="space-y-1.5 text-left">
                  <label className="text-[13px] font-medium text-gray-700">功能描述</label>
                  <textarea name="description" defaultValue={editing?.description} placeholder="描述此框架的使用场景..." className="w-full bg-white border border-gray-300 rounded-xl p-3 text-[15px] h-20 resize-none focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-sm" />
                </div>
                <div className="space-y-1.5 text-left">
                  <label className="text-[13px] font-medium text-gray-700">模板内容 (带括号占位符)</label>
                  <textarea name="template" defaultValue={editing?.template} placeholder="Role: [指定角色]..." className="w-full bg-[#F2F2F7] border border-gray-200 rounded-xl p-3 text-[13px] h-32 font-mono focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none transition-all shadow-inner" required />
                </div>
                <button type="submit" className="w-full py-3.5 bg-[#007AFF] text-white font-semibold rounded-xl mt-6 hover:bg-blue-600 transition-colors shadow-sm">保存</button>
             </form>
          </div>
        </div>
      )}
    </div>
  );
}

function CopyButton({ text }) {
  const [copied, setCopied] = useState(false);
  const handleCopy = () => {
    if (!text) return;
    navigator.clipboard.writeText(text);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };
  return (
    <button onClick={handleCopy} className="flex items-center gap-1.5 text-gray-500 hover:text-gray-900 transition-colors text-[12px] font-medium">
      {copied ? <Check size={14} className="text-green-500" /> : <Copy size={14} />}
      {copied ? '已复制' : '复制内容'}
    </button>
  );
}
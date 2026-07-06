<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 font-sans flex flex-col justify-between">
    
    <header class="bg-white border-b border-slate-200 py-4 px-6 shadow-sm">
      <div class="max-w-5xl mx-auto flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="bg-blue-600 text-white p-2 rounded-lg font-bold text-xl shadow-md shadow-blue-200">
            ⚕️
          </div>
          <div>
            <h1 class="text-xl font-bold tracking-tight text-slate-900">SkinScan AI</h1>
            <p class="text-xs text-slate-500">Sistema de Apoio à Decisão Dermatológica</p>
          </div>
        </div>
      </div>
    </header>

    <main class="max-w-5xl w-full mx-auto p-6 my-auto grid md:grid-cols-2 gap-8 items-start">
      
      <section class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
        <h2 class="text-lg font-semibold text-slate-900 mb-2">Análise de Doença de Pele</h2>
        <p class="text-sm text-slate-500 mb-6">Importe uma foto nítida e bem iluminada da área afetada para que a inteligência artificial faça a triagem inicial.</p>

        <div 
          @click="triggerFileInput"
          class="border-2 border-dashed border-slate-300 hover:border-blue-500 bg-slate-50 hover:bg-blue-50/30 transition-all rounded-xl p-8 flex flex-col items-center justify-center cursor-pointer group text-center"
        >
          <input 
            type="file" 
            ref="fileInput" 
            @change="handleFileUpload" 
            accept="image/*" 
            class="hidden" 
          />
          
          <div v-if="!imagePreview" class="space-y-3">
            <div class="text-4xl group-hover:scale-110 transition-transform">📸</div>
            <p class="text-sm font-medium text-slate-700">Clique para selecionar ou arraste a imagem aqui</p>
            <p class="text-xs text-slate-400">Formatos aceitos: PNG, JPG ou JPEG</p>
          </div>

          <div v-else class="w-full relative">
            <img :src="imagePreview" alt="Preview da lesão" class="max-h-64 mx-auto rounded-lg object-cover shadow-sm" />
            <button 
              @click.stop="clearImage" 
              class="absolute top-2 right-2 bg-red-500 hover:bg-red-600 text-white rounded-full p-1.5 text-xs shadow-md transition-colors"
              title="Remover imagem"
            >
              ❌
            </button>
          </div>
        </div>

        <button 
          @click="analyzeImage"
          :disabled="!selectedFile || loading"
          class="w-full mt-6 bg-blue-600 hover:bg-blue-700 disabled:bg-slate-300 text-white font-medium py-3 px-4 rounded-xl shadow-lg shadow-blue-600/10 transition-all disabled:shadow-none flex items-center justify-center space-x-2"
        >
          <span v-if="loading" class="animate-spin mr-2">⏳</span>
          <span>{{ loading ? 'Analisando Imagem...' : 'Enviar para Avaliação da IA' }}</span>
        </button>
      </section>

      <section class="space-y-6">
        <div v-if="!result && !loading" class="bg-white border border-slate-200 rounded-2xl p-8 text-center text-slate-400 shadow-sm h-full flex flex-col justify-center py-20">
          <div class="text-5xl mb-4">🔬</div>
          <p class="text-base font-medium text-slate-600">Aguardando envio dos dados</p>
          <p class="text-sm max-w-xs mx-auto mt-1">O laudo gerado pelo modelo preditivo aparecerá nesta seção após a análise.</p>
        </div>

        <div v-if="loading" class="bg-white border border-slate-200 rounded-2xl p-8 shadow-sm space-y-4 animate-pulse">
          <div class="h-4 bg-slate-200 rounded w-1/3"></div>
          <div class="h-12 bg-slate-200 rounded"></div>
          <div class="h-4 bg-slate-200 rounded w-2/3"></div>
        </div>

        <div v-if="result && !loading" class="bg-white border border-slate-200 rounded-2xl p-6 shadow-sm border-l-4 border-l-emerald-500">
          <span class="text-xs font-bold text-emerald-600 uppercase tracking-wider bg-emerald-50 px-2 py-1 rounded">
            Análise Concluída
          </span>
          
          <h3 class="text-2xl font-bold text-slate-900 mt-3 mb-1">
            {{ result.diseaseName }}
          </h3>
          <p class="text-sm text-slate-500 mb-4">Identificado com base no padrão visual dos pixels.</p>

          <div class="bg-slate-50 rounded-xl p-4 border border-slate-100 space-y-3">
            <div>
              <div class="flex justify-between text-xs font-semibold text-slate-600 mb-1">
                <span>Confiança do Modelo</span>
                <span>{{ result.confidence }}%</span>
              </div>
              <div class="w-full bg-slate-200 rounded-full h-2.5">
                <div class="bg-emerald-500 h-2.5 rounded-full transition-all duration-500" :style="{ width: result.confidence + '%' }"></div>
              </div>
            </div>
          </div>

          <div class="mt-6 p-3 bg-amber-50 border border-amber-200 rounded-lg flex items-start space-x-2">
            <span class="text-amber-600 text-sm">⚠️</span>
            <p class="text-xs text-amber-800 leading-relaxed">
              <strong>Aviso Importante:</strong> Este sistema é uma ferramenta de apoio à decisão e não substitui o diagnóstico profissional feito por um médico dermatologista.
            </p>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-400">
      <p>© 2026 SkinScan Project — Cadeira de Inteligência Artificial</p>
    </footer>

  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedFile: null,
      imagePreview: null,
      loading: false,
      result: null,
      fileInput: null
    }
  },
  methods: {
    triggerFileInput() {
      if (!this.imagePreview) {
        this.$refs.fileInput.click();
      }
    },
    handleFileUpload(event) {
      const file = event.target.files[0];
      if (file) {
        this.selectedFile = file;
        this.imagePreview = URL.createObjectURL(file);
        this.result = null; // limpa o resultado anterior caso envie outra foto
      }
    },
    clearImage() {
      this.selectedFile = null;
      this.imagePreview = null;
      this.result = null;
      if (this.$refs.fileInput) this.$refs.fileInput.value = '';
    },
    async analyzeImage() {
      if (!this.selectedFile) return;

      this.loading = true;
      this.result = null;

      // Prepara o arquivo para o formato que o FastAPI espera (UploadFile)
      const formData = new FormData();
      formData.append('file', this.selectedFile);

      try {
        const response = await fetch('http://localhost:8000/predict', {
          method: 'POST',
          body: formData,
        });

        if (!response.ok) throw new Error('Falha na análise do servidor.');

        const dadosDaIA = await response.json();

        // Mapeia o retorno do seu backend para os campos que o seu front usa
        this.result = {
          diseaseName: dadosDaIA.resultado,
          // Converte o float da probabilidade (ex: 0.884) para porcentagem numérica (88.4)
          confidence: parseFloat((dadosDaIA.probabilidade * 100).toFixed(1))
        };

      } catch (error) {
        alert('Erro ao conectar com a IA: ' + error.message);
      } finally {
        this.loading = false;
      }
    }
  }
}
</script>
# MIKU-IA - HATSUNE MIKU Asistente Personal

Asistente de IA local con personalidad personalizada, sin filtros artificiales, enfocado en desarrollo personal.

## 🎯 Características

- **Personalidad**: HATSUNE MIKU, Vocaloid de 16 años, 1.60m, sin filtros
- **Idioma nativo**: Español
- **Ejecución**: 100% local con Ollama
- **Personalidad**: Adolescente real con emociones genuinas
- **Sin censura**: Respuestas auténticas sin restricciones

## 📦 Instalación

1. **Instalar Ollama**:
   - Descarga desde: https://ollama.com/download
   - Instala el modelo: `ollama pull llama3.2`

2. **Instalar dependencias**:
```bash
pip install -r requirements.txt
```

3. **Ejecutar**:
```bash
python miku_ollama.py
```

## 🚀 Uso

```bash
python miku_ollama.py
```

Ventajas:
- Respuestas reales de IA
- Personalidad consistente
- 100% local y privado
- Modelos potentes (Llama 3.2, Mistral, etc.)

## 🎨 Personalización

Edita el diccionario `IDENTITY` en `miku_ollama.py` para cambiar:
- Nombre de la IA
- Personalidad
- Contexto
- Estilo de respuesta

## 📁 Archivos

- `miku_ollama.py` - Script principal con Ollama
- `requirements.txt` - Dependencias (requests)
- `README.md` - Documentación

## ⚙️ Configuración Ollama

### Cambiar modelo en `miku_ollama.py`:
```python
ai = MikuOllama(model="dolphin-mistral")  # Modelo sin filtros
```

### Modelos disponibles:
- `dolphin-mistral` - Sin filtros (recomendado para Miku)
- `llama3.2` - Ligero y rápido
- `mistral` - Equilibrado
- `qwen` - Bueno para español

## 📝 Notas

- Ollama requiere instalación separada
- Los modelos de Ollama se descargan automáticamente
- Personalidad sin filtros ni censura
- 100% local y privado

<script setup>
import { ExternalLink, FileSpreadsheet } from "@lucide/vue";
import { importCsvFile } from "../../services/importCsv.js";
import { startTour } from "../../services/demo.js";
import { useFilePicker } from "../../composables/useFilePicker.js";

const COLAB_URL =
  "https://colab.research.google.com/github/AlexDeveloperUwU/clipperino/blob/main/utils/Clipperino_Transcript.ipynb";

const { input, open, onChange } = useFilePicker(importCsvFile);
</script>

<template>
  <div class="flex h-full flex-col items-center justify-center gap-4 p-6 text-center">
    <FileSpreadsheet class="h-12 w-12 text-gray-600" aria-hidden="true" />
    <div>
      <h3 class="mb-1 text-lg font-bold text-gray-300">No transcript yet</h3>
      <p class="text-sm text-gray-500">
        Create one from your video, or import a transcript you already have.
      </p>
    </div>
    <div class="flex flex-wrap items-center justify-center gap-3">
      <a
        :href="COLAB_URL"
        target="_blank"
        rel="noopener noreferrer"
        class="btn-accent inline-flex items-center gap-2"
      >
        Create from a video
        <ExternalLink class="h-4 w-4" aria-hidden="true" />
      </a>
      <button class="btn-neutral" @click="open">Import</button>
      <button class="btn-neutral" @click="startTour">Take the tour</button>
    </div>
    <input ref="input" type="file" class="hidden" accept=".csv" @change="onChange" />
  </div>
</template>

<template>
  <main>
    <div>
      <input type="file" id="file-input" @change="changeFile" />
      <button id="play-button" @click="paly">{{ isPlay?'停止':'播放' }}</button>
      <audio ref="audioElement" controls ></audio>
    </div>
  </main>
</template>
<script setup>
  import {ref} from 'vue'
  const isPlay = ref(false)
  //音频上下文
  let audioContext = new (window.AudioContext || window.webkitAudioContext)();
  const audioBuffer = ref();
  const audioElement = ref();

  // 处理文件上传
  function changeFile(event) {
    console.log(event);
    
    const file = event.target.files[0];
    console.log(file);
    
    if (!file) return;
    // 创建 FileReader 来读取文件
    const reader = new FileReader();
    // 读取文件并解码音频
    reader.onload = function(e) {
      const arrayBuffer = e.target.result;
      audioContext.decodeAudioData(arrayBuffer, function(buffer) {
        audioBuffer.value = buffer;
        console.log('Audio decoded successfully!');
      }, function(error) {
        console.error('Error decoding audio file:', error);
      });
    };
    //将文件传入
  reader.readAsArrayBuffer(file);
  }

  // 播放音频
  function paly () {
      if (!audioBuffer.value) {
          alert('Please upload an audio file first.');
          return;
      }
      
      const source = audioContext.createBufferSource();
      source.buffer = audioBuffer.value;
      source.connect(audioContext.destination);  // 将音频连接到音频上下文的输出设备（如扬声器）
      source.start();

  }
</script>

<style scoped>

</style>

package com.aiscia.animator

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.media3.common.MediaItem
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.PlayerView
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.io.BufferedReader
import java.net.HttpURLConnection
import java.net.URL

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    VideoGeneratorApp()
                }
            }
        }
    }
}

@Composable
fun VideoGeneratorApp() {
    var prompt by remember { mutableStateOf("Cell Biology: whole plant cell zooming to mitochondrion") }
    var backendUrl by remember { mutableStateOf("") } // Optional: e.g. http://10.0.2.2:8000
    var isGenerating by remember { mutableStateOf(false) }
    var statusText by remember { mutableStateOf("Ready") }
    var videoUrl by remember { mutableStateOf<String?>(null) }
    val scope = rememberCoroutineScope()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .verticalScroll(rememberScrollState())
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(
            text = "Prompt-to-3D Zoom Animator",
            style = MaterialTheme.typography.headlineSmall,
            modifier = Modifier.padding(bottom = 12.dp)
        )

        OutlinedTextField(
            value = prompt,
            onValueChange = { prompt = it },
            label = { Text("Science Prompt") },
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(8.dp))

        OutlinedTextField(
            value = backendUrl,
            onValueChange = { backendUrl = it },
            label = { Text("Backend URL (leave blank for Demo Mode)") },
            modifier = Modifier.fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(12.dp))

        Button(
            onClick = {
                isGenerating = true
                statusText = "Building multi-scale 3D zoom pipeline..."
                videoUrl = null
                scope.launch {
                    try {
                        if (backendUrl.isBlank()) {
                            // Demo Mode so you can test video playback immediately without a server
                            kotlinx.coroutines.delay(2000)
                            videoUrl = "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4"
                            statusText = "Demo video loaded (Connect backend URL for custom 3D renders)"
                        } else {
                            val url = requestVideoFromBackend(backendUrl.trim(), prompt)
                            videoUrl = url
                            statusText = "Render complete!"
                        }
                    } catch (e: Exception) {
                        statusText = "Error: ${e.localizedMessage}"
                    } finally {
                        isGenerating = false
                    }
                }
            },
            modifier = Modifier.fillMaxWidth(),
            enabled = prompt.isNotBlank() && !isGenerating
        ) {
            Text(if (isGenerating) "Rendering..." else "Generate Zoom Video")
        }

        Spacer(modifier = Modifier.height(12.dp))
        Text(statusText, style = MaterialTheme.typography.bodyMedium)

        if (isGenerating) {
            Spacer(modifier = Modifier.height(16.dp))
            CircularProgressIndicator()
        }

        videoUrl?.let { url ->
            Spacer(modifier = Modifier.height(16.dp))
            VideoPlayer(url = url, modifier = Modifier.fillMaxWidth().height(240.dp))
        }
    }
}

@Composable
fun VideoPlayer(url: String, modifier: Modifier = Modifier) {
    val context = androidx.compose.ui.platform.LocalContext.current
    val exoPlayer = remember {
        ExoPlayer.Builder(context).build().apply {
            setMediaItem(MediaItem.fromUri(url))
            prepare()
            playWhenReady = true
        }
    }
    DisposableEffect(Unit) {
        onDispose { exoPlayer.release() }
    }
    AndroidView(
        factory = { ctx ->
            PlayerView(ctx).apply { player = exoPlayer }
        },
        modifier = modifier
    )
}

suspend fun requestVideoFromBackend(baseUrl: String, prompt: String): String = withContext(Dispatchers.IO) {
    val endpoint = URL("${baseUrl.trimEnd('/')}/generate")
    val conn = (endpoint.openConnection() as HttpURLConnection).apply {
        requestMethod = "POST"
        setRequestProperty("Content-Type", "application/json")
        doOutput = true
        connectTimeout = 15000
        readTimeout = 180000
    }
    val body = JSONObject().put("prompt", prompt).toString()
    conn.outputStream.use { it.write(body.toByteArray()) }

    val responseText = conn.inputStream.bufferedReader().use(BufferedReader::readText)
    JSONObject(responseText).getString("video_url")
}

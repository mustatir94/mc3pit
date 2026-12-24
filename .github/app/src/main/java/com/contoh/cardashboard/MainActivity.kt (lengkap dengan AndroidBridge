package com.contoh.cardashboard

import android.Manifest
import android.annotation.SuppressLint
import android.content.Context
import android.content.Intent
import android.content.pm.ActivityInfo
import android.content.pm.PackageManager
import android.media.AudioManager
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.view.KeyEvent
import android.view.WindowManager
import android.webkit.GeolocationPermissions
import android.webkit.JavascriptInterface
import android.webkit.PermissionRequest
import android.webkit.WebChromeClient
import android.webkit.WebResourceRequest
import android.webkit.WebSettings
import android.webkit.WebView
import android.webkit.WebViewClient
import android.widget.Toast
import androidx.activity.OnBackPressedCallback
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import androidx.core.view.WindowCompat
import androidx.core.view.WindowInsetsCompat
import androidx.core.view.WindowInsetsControllerCompat

class MainActivity : AppCompatActivity() {

    private lateinit var webView: WebView
    private val permRequestCode = 101

    @SuppressLint("SetJavaScriptEnabled")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE
        window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            window.attributes.layoutInDisplayCutoutMode =
                WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
        }

        webView = WebView(this)
        setContentView(webView)
        enableImmersiveFullscreen()

        setupWebView()
        requestRuntimePermissions()
        startCarMonitorService()
        promptOverlayPermissionOnce()

        onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
            override fun handleOnBackPressed() {
                if (webView.canGoBack()) {
                    webView.goBack()
                } else {
                    moveTaskToBack(true)
                }
            }
        })

        webView.loadUrl("file:///android_asset/index.html")
    }

    @SuppressLint("SetJavaScriptEnabled")
    private fun setupWebView() {
        webView.settings.apply {
            javaScriptEnabled = true
            domStorageEnabled = true
            databaseEnabled = true
            useWideViewPort = true
            loadWithOverviewMode = true
            textZoom = 100
            setSupportZoom(false)
            builtInZoomControls = false
            displayZoomControls = false
            setSupportMultipleWindows(false)
            mediaPlaybackRequiresUserGesture = false
            mixedContentMode = WebSettings.MIXED_CONTENT_COMPATIBILITY_MODE
            allowFileAccess = true
            setGeolocationEnabled(true)
        }

        webView.addJavascriptInterface(AndroidBridge(), "AndroidBridge")

        webView.webChromeClient = object : WebChromeClient() {
            override fun onGeolocationPermissionsShowPrompt(
                origin: String?,
                callback: GeolocationPermissions.Callback?
            ) {
                callback?.invoke(origin, true, false)
            }

            override fun onPermissionRequest(request: PermissionRequest?) {
                runOnUiThread {
                    request?.grant(request.resources)
                }
            }
        }

        webView.webViewClient = object : WebViewClient() {
            override fun shouldOverrideUrlLoading(
                view: WebView?,
                request: WebResourceRequest?
            ): Boolean {
                val uri = request?.url ?: return false
                val scheme = uri.scheme?.lowercase() ?: return false
                val urlStr = uri.toString()

                if (scheme == "file" && urlStr.startsWith("file:///android_asset/")) {
                    return false
                }
                if (scheme == "intent") {
                    return handleIntentUri(urlStr)
                }
                openExternalUri(uri)
                return true
            }
        }

        CarConnectMonitorService.onConnectionChanged = { connected ->
            runOnUiThread {
                if (::webView.isInitialized) {
                    webView.evaluateJavascript(
                        "window.onAndroidAutoStatus && window.onAndroidAutoStatus($connected);",
                        null
                    )
                }
            }
        }
    }

    private fun handleIntentUri(intentUri: String): Boolean {
        return try {
            val intent = Intent.parseUri(intentUri, Intent.URI_INTENT_SCHEME).apply {
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            if (intent.resolveActivity(packageManager) != null) {
                startActivity(intent)
            } else {
                val fallback = intent.getStringExtra("browser_fallback_url")
                if (!fallback.isNullOrBlank()) {
                    openExternalUri(Uri.parse(fallback))
                } else {
                    Toast.makeText(this, "Aplikasi belum dipasang.", Toast.LENGTH_SHORT).show()
                }
            }
            true
        } catch (_: Exception) {
            true
        }
    }

    private fun openExternalUri(uri: Uri) {
        try {
            val intent = Intent(Intent.ACTION_VIEW, uri).apply {
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            startActivity(intent)
        } catch (_: Exception) {
            Toast.makeText(this, "Tidak dapat membuka pautan.", Toast.LENGTH_SHORT).show()
        }
    }

    private fun enableImmersiveFullscreen() {
        WindowCompat.setDecorFitsSystemWindows(window, false)
        val controller = WindowInsetsControllerCompat(window, window.decorView)
        controller.hide(WindowInsetsCompat.Type.systemBars())
        controller.systemBarsBehavior =
            WindowInsetsControllerCompat.BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE
    }

    override fun onWindowFocusChanged(hasFocus: Boolean) {
        super.onWindowFocusChanged(hasFocus)
        if (hasFocus) enableImmersiveFullscreen()
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)
        if (intent.getBooleanExtra("from_android_auto", false) && ::webView.isInitialized) {
            webView.evaluateJavascript(
                "window.onAndroidAutoStatus && window.onAndroidAutoStatus(true);",
                null
            )
        }
    }

    private fun requestRuntimePermissions() {
        val needed = mutableListOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION,
            Manifest.permission.RECORD_AUDIO
        )
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            needed.add(Manifest.permission.POST_NOTIFICATIONS)
        }
        val missing = needed.filter {
            ContextCompat.checkSelfPermission(this, it) != PackageManager.PERMISSION_GRANTED
        }
        if (missing.isNotEmpty()) {
            ActivityCompat.requestPermissions(this, missing.toTypedArray(), permRequestCode)
        }
    }

    private fun startCarMonitorService() {
        try {
            val monitorIntent = Intent(this, CarConnectMonitorService::class.java)
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                startForegroundService(monitorIntent)
            } else {
                startService(monitorIntent)
            }
        } catch (_: Exception) {
            // Elak crash jika sistem ROM menyekat foreground service
        }
    }

    private fun promptOverlayPermissionOnce() {
        if (Settings.canDrawOverlays(this)) return
        val prefs = getSharedPreferences("dashboard_prefs", Context.MODE_PRIVATE)
        if (prefs.getBoolean("asked_overlay", false)) return
        prefs.edit().putBoolean("asked_overlay", true).apply()

        AlertDialog.Builder(this)
            .setTitle("Auto-Buka Android Auto")
            .setMessage("Benarkan 'Display over other apps' supaya dashboard boleh terus terbuka apabila USB atau Wireless Android Auto bersambung.")
            .setPositiveButton("Benarkan") { _, _ ->
                try {
                    val overlayIntent = Intent(
                        Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                        Uri.parse("package:$packageName")
                    )
                    startActivity(overlayIntent)
                } catch (_: Exception) {
                }
            }
            .setNegativeButton("Nanti", null)
            .show()
    }

    private fun dispatchMediaKey(keyCode: Int) {
        val audioManager = getSystemService(Context.AUDIO_SERVICE) as? AudioManager ?: return
        audioManager.dispatchMediaKeyEvent(KeyEvent(KeyEvent.ACTION_DOWN, keyCode))
        audioManager.dispatchMediaKeyEvent(KeyEvent(KeyEvent.ACTION_UP, keyCode))
    }

    inner class AndroidBridge {

        @JavascriptInterface
        fun launchApp(pkg: String, fallbackUrl: String) {
            runOnUiThread {
                try {
                    val launchIntent = packageManager.getLaunchIntentForPackage(pkg)
                    if (launchIntent != null) {
                        launchIntent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                        startActivity(launchIntent)
                    } else if (fallbackUrl.isNotBlank()) {
                        openExternalUri(Uri.parse(fallbackUrl))
                    }
                } catch (_: Exception) {
                    if (fallbackUrl.isNotBlank()) openExternalUri(Uri.parse(fallbackUrl))
                }
            }
        }

        @JavascriptInterface
        fun launchGeo(pkg: String, geoUri: String, fallbackUrl: String) {
            runOnUiThread {
                try {
                    val geoIntent = Intent(Intent.ACTION_VIEW, Uri.parse(geoUri)).apply {
                        setPackage(pkg)
                        addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                    }
                    if (geoIntent.resolveActivity(packageManager) != null) {
                        startActivity(geoIntent)
                    } else {
                        launchApp(pkg, fallbackUrl)
                    }
                } catch (_: Exception) {
                    launchApp(pkg, fallbackUrl)
                }
            }
        }

        @JavascriptInterface
        fun searchSmartTube(pkg: String, query: String, fallbackUrl: String) {
            runOnUiThread {
                try {
                    val searchUri = Uri.parse(
                        "https://www.youtube.com/results?search_query=${Uri.encode(query)}"
                    )
                    val intent = Intent(Intent.ACTION_VIEW, searchUri).apply {
                        setPackage(pkg)
                        addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                    }
                    if (intent.resolveActivity(packageManager) != null) {
                        startActivity(intent)
                    } else {
                        launchApp(pkg, fallbackUrl)
                    }
                } catch (_: Exception) {
                    launchApp(pkg, fallbackUrl)
                }
            }
        }

        @JavascriptInterface
        fun mediaPlayPause() {
            runOnUiThread { dispatchMediaKey(KeyEvent.KEYCODE_MEDIA_PLAY_PAUSE) }
        }

        @JavascriptInterface
        fun mediaPrev() {
            runOnUiThread { dispatchMediaKey(KeyEvent.KEYCODE_MEDIA_PREVIOUS) }
        }

        @JavascriptInterface
        fun mediaNext() {
            runOnUiThread { dispatchMediaKey(KeyEvent.KEYCODE_MEDIA_NEXT) }
        }
    }

    override fun onDestroy() {
        CarConnectMonitorService.onConnectionChanged = null
        if (::webView.isInitialized) {
            webView.destroy()
        }
        super.onDestroy()
    }
}

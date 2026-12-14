package com.example.droidloop

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.os.Bundle
import android.provider.Settings
import android.text.TextUtils
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.core.content.ContextCompat

class MainActivity : AppCompatActivity() {

    private lateinit var statusText: TextView
    private lateinit var logText: TextView
    private lateinit var goalInput: EditText
    private lateinit var intervalInput: EditText
    private lateinit var maxStepsInput: EditText
    private lateinit var enableServiceBtn: Button
    private lateinit var runBtn: Button
    private lateinit var stopBtn: Button

    private val loopReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            val state = intent.getStringExtra(VisionLoopService.EXTRA_STATE) ?: return
            val message = intent.getStringExtra(VisionLoopService.EXTRA_MESSAGE) ?: ""
            statusText.text = "Статус: $state"
            if (message.isNotEmpty()) {
                logText.text = "$message\n\n${logText.text}".take(4000)
            }
            val running = state == "running"
            runBtn.isEnabled = !running
            stopBtn.isEnabled = running
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        statusText = findViewById(R.id.statusText)
        logText = findViewById(R.id.logText)
        goalInput = findViewById(R.id.goalInput)
        intervalInput = findViewById(R.id.intervalInput)
        maxStepsInput = findViewById(R.id.maxStepsInput)
        enableServiceBtn = findViewById(R.id.enableServiceBtn)
        runBtn = findViewById(R.id.runBtn)
        stopBtn = findViewById(R.id.stopBtn)

        goalInput.setText("Открой раздел «Сеть и интернет» и включи переключатель Wi-Fi")
        intervalInput.setText("1200")
        maxStepsInput.setText("6")

        enableServiceBtn.setOnClickListener {
            startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
        }

        runBtn.setOnClickListener {
            if (!isAccessibilityEnabled()) {
                statusText.text = "Ошибка: сначала включите сервис DroidLoop в Спецвозможностях"
                return@setOnClickListener
            }
            val goal = goalInput.text.toString().trim()
            if (goal.isEmpty()) {
                statusText.text = "Ошибка: введите задачу для нейросети"
                return@setOnClickListener
            }
            val interval = intervalInput.text.toString().toLongOrNull()?.coerceAtLeast(300L) ?: 1200L
            val maxSteps = maxStepsInput.text.toString().toIntOrNull()?.coerceIn(1, 20) ?: 6

            logText.text = ""
            VisionLoopService.startTask(goal, interval, maxSteps)
        }

        stopBtn.setOnClickListener {
            VisionLoopService.stopTask()
        }
    }

    override fun onStart() {
        super.onStart()
        ContextCompat.registerReceiver(
            this,
            loopReceiver,
            IntentFilter(VisionLoopService.ACTION_LOOP_EVENT),
            ContextCompat.RECEIVER_NOT_EXPORTED
        )
        refreshAccessibilityState()
    }

    override fun onStop() {
        unregisterReceiver(loopReceiver)
        super.onStop()
    }

    private fun refreshAccessibilityState() {
        val enabled = isAccessibilityEnabled()
        enableServiceBtn.text = if (enabled) {
            "Сервис спецвозможностей включён"
        } else {
            "Включить спецвозможности Android"
        }
    }

    private fun isAccessibilityEnabled(): Boolean {
        val serviceId = "$packageName/${VisionLoopService::class.java.canonicalName}"
        val enabledServices = Settings.Secure.getString(
            contentResolver,
            Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES
        ) ?: return false
        val splitter = TextUtils.SimpleStringSplitter(':')
        splitter.setString(enabledServices)
        while (splitter.hasNext()) {
            if (splitter.next().equals(serviceId, ignoreCase = true)) {
                return true
            }
        }
        return false
    }
}

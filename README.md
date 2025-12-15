# desafioDePortif-lio
aprendendo kotlin
==> package com.example.portfolioshare

import android.content.Intent
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.portfolioshare.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    private val projetos = listOf(
        Projeto(
            "App Tarefas",
            "Gerenciador de tarefas em Kotlin",
            "https://github.com/seuusuario/app-tarefas"
        ),
        Projeto(
            "App Clima",
            "Consulta clima usando API REST",
            "https://github.com/seuusuario/app-clima"
        ),
        Projeto(
            "App Portfólio",
            "Aplicativo para divulgar projetos",
            "https://github.com/seuusuario/app-portfolio"
        )
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        setupRecyclerView()

        binding.btnCompartilhar.setOnClickListener {
            compartilharPortfolio()
        }
    }

    private fun setupRecyclerView() {
        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        binding.recyclerView.adapter = ProjetoAdapter(projetos)
    }

    private fun compartilharPortfolio() {
        val texto = buildString {
            append("🚀 Meu Portfólio Android\n\n")
            projetos.forEach {
                append("📱 ${it.nome}\n")
                append("${it.descricao}\n")
                append("${it.link}\n\n")
            }
        }

        val intent = Intent(Intent.ACTION_SEND).apply {
            type = "text/plain"
            putExtra(Intent.EXTRA_TEXT, texto)
        }

        startActivity(Intent.createChooser(intent, "Compartilhar portfólio"))
    }
}

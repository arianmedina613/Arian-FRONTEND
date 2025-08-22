<template>
  <div class="page">
    <!-- Sección para crear un nuevo incidente -->
    <div class="new-incidence">
      <h2>Nuevo Incidente</h2>
      <form @submit.prevent="addIncidence">
        <input v-model="newIncidence.type" placeholder="Tipo" required />
        <input v-model="newIncidence.location" placeholder="Ubicación" required />
        <textarea v-model="newIncidence.description" placeholder="Descripción" required></textarea>
        <button type="submit">Agregar</button>
      </form>
    </div>

    <!-- Sección de incidencias -->
    <div class="incidence-list">
      <h2>Mis Incidencias</h2>
      <button @click="logout" class="logout-button">Cerrar Sesión</button>

      <div v-if="incidences.length">
        <div v-for="i in incidences" :key="i.id" class="incidence-item">
          <h3>
            {{ i.type }}
            <span class="status" :class="i.status">{{ i.status }}</span>
          </h3>
          <p><strong>Ubicación:</strong> {{ i.location }}</p>
          <p>{{ i.description }}</p>
          <p v-if="i.attachment">
            <a :href="getFileUrl(i.attachment)" target="_blank">Ver adjunto</a>
          </p>
          <small>Registrado el: {{ formateDate(i.created_at) }}</small>
        </div>
      </div>
      <p v-else>No hay incidencias registradas.</p>
    </div>

    <!-- Sección de reportes exportables -->
    <div class="reports-export">
      <h2>Reportes Exportables</h2>
      <div class="export-buttons">
        <button @click="exportPDF">Exportar PDF</button>
        <button @click="exportExcel">Exportar Excel</button>
      </div>

      <table v-if="incidences.length" class="reports-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Tipo</th>
            <th>Ubicación</th>
            <th>Descripción</th>
            <th>Estado</th>
            <th>Fecha</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="r in incidences" :key="r.id">
            <td>{{ r.id }}</td>
            <td>{{ r.type }}</td>
            <td>{{ r.location }}</td>
            <td>{{ r.description }}</td>
            <td>{{ r.status }}</td>
            <td>{{ formateDate(r.created_at) }}</td>
          </tr>
        </tbody>
      </table>
      <p v-else>No hay reportes para exportar.</p>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, onMounted } from 'vue'
import axios from '@/api/axios'
import { useUserStore } from '@/stores/user'
import { useRouter } from 'vue-router'
import jsPDF from 'jspdf'
import autoTable from 'jspdf-autotable' // <-- importante
import * as XLSX from 'xlsx'

const incidences = ref([])
const newIncidence = reactive({ type: '', location: '', description: '' })
const archivo = ref(null)

const userStore = useUserStore()
const router = useRouter()

// Obtener incidencias al montar
onMounted(async () => {
  try {
    const res = await axios.get('/api/reports')
    incidences.value = res.data
  } catch (error) {
    console.error('Error al obtener reportes:', error)
    router.push('/login')
  }
})

// Manejar cambio de archivo
const onFileChange = (e) => {
  archivo.value = e.target.files[0]
}

// Guardar incidencia en Laravel
const addIncidence = async () => {
  try {
    await axios.get('/sanctum/csrf-cookie')

    const formData = new FormData()
    formData.append('type', newIncidence.type)
    formData.append('location', newIncidence.location)
    formData.append('description', newIncidence.description)
    if (archivo.value) formData.append('attachment', archivo.value)

    const res = await axios.post('/api/reports', formData, {
      headers: { 'Content-Type': 'multipart/form-data' },
    })

    incidences.value.push(res.data)
    newIncidence.type = ''
    newIncidence.location = ''
    newIncidence.description = ''
    archivo.value = null
  } catch (error) {
    console.error('Error al guardar incidencia:', error.response || error)
  }
}

// Cerrar sesión
const logout = async () => {
  await userStore.logout()
  router.push('/login')
}

// Obtener URL de archivo
const getFileUrl = (path) => `http://127.0.0.1:8000/storage/${path}`

// Formatear fecha
const formateDate = (datetime) => new Date(datetime).toLocaleDateString()

// Exportar PDF con jsPDF + autoTable
const exportPDF = () => {
  const doc = new jsPDF()
  doc.setFontSize(18)
  doc.setTextColor(55, 65, 81)
  doc.text('Reporte de Incidencias', 14, 20)

  const tableColumn = ['ID', 'Tipo', 'Ubicación', 'Descripción', 'Estado', 'Fecha']
  const tableRows = incidences.value.map((r) => [
    r.id,
    r.type,
    r.location,
    r.description,
    r.status.charAt(0).toUpperCase() + r.status.slice(1),
    formateDate(r.created_at),
  ])

  autoTable(doc, {
    head: [tableColumn],
    body: tableRows,
    startY: 30,
    theme: 'striped',
    headStyles: { fillColor: [59, 130, 246], textColor: 255, fontStyle: 'bold' },
    bodyStyles: { fontSize: 10, textColor: [55, 65, 81] },
    alternateRowStyles: { fillColor: [243, 244, 246] },
  })

  doc.save('reporte_incidencias.pdf')
}

// Exportar Excel
const exportExcel = () => {
  const tableData = incidences.value.map((r) => ({
    ID: r.id,
    Tipo: r.type,
    Ubicación: r.location,
    Descripción: r.description,
    Estado: r.status,
    Fecha: formateDate(r.created_at),
  }))
  const worksheet = XLSX.utils.json_to_sheet(tableData)
  const workbook = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(workbook, worksheet, 'Reportes')
  XLSX.writeFile(workbook, 'reporte_incidencias.xlsx')
}
</script>

<style scoped>
.page {
            max-width: 1050px;
            margin: 2rem auto;
            padding: 1.5rem;
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4e7eb 100%);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .new-incidence {
            background: linear-gradient(to bottom right, #ffffff, #f8fafc);
            padding: 2.2rem;
            margin-bottom: 2.5rem;
            border-radius: 18px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.06);
            transition: all 0.3s ease;
            border: 1px solid #e2e6eb;
        }
        
        .new-incidence:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.1);
        }
        
        .new-incidence h2 {
            margin-bottom: 1.5rem;
            color: #1a202c;
            font-weight: 600;
            font-size: 1.8rem;
            text-align: center;
            border-bottom: 2px dashed #e2e8f0;
            padding-bottom: 0.8rem;
        }
        
        .new-incidence input,
        .new-incidence textarea {
            width: 100%;
            margin-bottom: 1.3rem;
            padding: 0.9rem 1.2rem;
            border-radius: 12px;
            border: 1px solid #d1d9e6;
            transition: all 0.3s;
            font-family: 'Poppins', sans-serif;
            background: #f8fafc;
            box-shadow: inset 2px 2px 5px #e2e8f0, 
                        inset -2px -2px 5px #ffffff;
        }
        
        .new-incidence input:focus,
        .new-incidence textarea:focus {
            border-color: #667eea;
            outline: none;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2),
                        inset 2px 2px 5px #e2e8f0, 
                        inset -2px -2px 5px #ffffff;
        }
        
        .new-incidence button {
            padding: 0.9rem 1.8rem;
            background: linear-gradient(to right, #667eea, #764ba2);
            color: white;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            display: block;
            margin: 0 auto;
            box-shadow: 0 4px 10px rgba(102, 126, 234, 0.3);
        }
        
        .new-incidence button:hover {
            background: linear-gradient(to right, #5a6fd8, #6a40a0);
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(102, 126, 234, 0.4);
        }
        
        .logout-button {
            background: linear-gradient(to right, #ff758c, #ff7eb3);
            color: white;
            padding: 0.7rem 1.4rem;
            border: none;
            margin-bottom: 2rem;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
            box-shadow: 0 4px 10px rgba(255, 117, 140, 0.3);
            display: block;
            margin-left: auto;
        }
        
        .logout-button:hover {
            background: linear-gradient(to right, #ff6584, #ff70a8);
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(255, 117, 140, 0.4);
        }
        
        .incidence-item {
            background: linear-gradient(to bottom right, #ffffff, #f8fafc);
            padding: 1.8rem;
            margin-bottom: 1.3rem;
            border-left: 8px solid;
            border-image: linear-gradient(to bottom, #667eea, #764ba2) 1;
            border-radius: 16px;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.05);
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        
        .incidence-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(to right, #667eea, #764ba2);
            opacity: 0.7;
        }
        
        .incidence-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
        }
        
        .status {
            font-size: 0.8rem;
            margin-left: 1rem;
            padding: 0.35rem 0.8rem;
            border-radius: 10px;
            text-transform: uppercase;
            font-weight: 600;
            letter-spacing: 0.5px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
        
        .status.pending {
            background: linear-gradient(to right, #f6d365, #fda085);
            color: #7c2d12;
        }
        
        .status.in_review {
            background: linear-gradient(to right, #84fab0, #8fd3f4);
            color: #1e3a8a;
        }
        
        .status.resolved {
            background: linear-gradient(to right, #a8edea, #fed6e3);
            color: #500724;
        }

        .reports-export {
            margin-top: 3rem;
            background: linear-gradient(to bottom right, #ffffff, #f8fafc);
            padding: 2.2rem;
            border-radius: 18px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.06);
            border: 1px solid #e2e6eb;
        }
        
        .reports-export h2 {
            color: #1a202c;
            margin-bottom: 1.5rem;
            font-weight: 600;
            font-size: 1.8rem;
            text-align: center;
            border-bottom: 2px dashed #e2e8f0;
            padding-bottom: 0.8rem;
        }
        
        .export-buttons {
            margin-bottom: 1.8rem;
            text-align: center;
        }
        
        .export-buttons button {
            margin-right: 0.9rem;
            padding: 0.75rem 1.5rem;
            border: none;
            color: white;
            border-radius: 12px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
        }
        
        .export-buttons button:first-child {
            background: linear-gradient(to right, #4facfe, #00f2fe);
        }
        
        .export-buttons button:first-child:hover {
            background: linear-gradient(to right, #3aa0fd, #00e1fe);
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(79, 172, 254, 0.4);
        }
        
        .export-buttons button:nth-child(2) {
            background: linear-gradient(to right, #ff9a9e, #fad0c4);
        }
        
        .export-buttons button:nth-child(2):hover {
            background: linear-gradient(to right, #ff8a8e, #f9c6b8);
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(255, 154, 158, 0.4);
        }

        .reports-table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 0;
            margin-top: 1.5rem;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.06);
        }
        
        .reports-table th,
        .reports-table td {
            border: 1px solid #e2e8f0;
            padding: 1rem;
            text-align: left;
        }
        
        .reports-table th {
            background: linear-gradient(to right, #f8fafc, #e2e8f0);
            color: #2d3748;
            font-weight: 600;
            text-transform: uppercase;
            font-size: 0.9rem;
            letter-spacing: 0.5px;
        }
        
        .reports-table tr:nth-child(even) {
            background: #f8fafc;
        }
        
        .reports-table tr:hover {
            background: #f1f5f9;
        }

        @media (max-width: 768px) {
            .page {
                padding: 1rem;
                margin: 1rem auto;
            }
            
            .new-incidence,
            .reports-export {
                padding: 1.5rem;
            }
            
            .export-buttons button {
                margin-bottom: 0.8rem;
                width: 100%;
                display: block;
            }
            
            .reports-table {
                font-size: 0.85rem;
            }
            
            .reports-table th,
            .reports-table td {
                padding: 0.7rem;
            }
        }
</style>

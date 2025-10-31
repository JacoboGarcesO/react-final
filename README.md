```jsx
import { useState } from 'react';

export default function TaskCreator() {
  const [task, setTask] = useState({
    id: '',
    nombre: '',
    descripcion: ''
  });
  const [tasks, setTasks] = useState([]);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setTask(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = () => {
    setTasks(prev => [...prev, { ...task }]);
    setTask({
      id: '',
      nombre: '',
      descripcion: ''
    });
  };

  return (
    <div style={styles.body}>
      <style>{`
        * {
          margin: 0;
          padding: 0;
          box-sizing: border-box;
        }
      `}</style>
      
      <div style={styles.container}>
        <div style={styles.card}>
          <h1 style={styles.h1}>Crear Nueva Tarea</h1>
          
          <div style={styles.formGroup}>
            <label htmlFor="id" style={styles.label}>ID</label>
            <input
              type="text"
              id="id"
              name="id"
              value={task.id}
              onChange={handleChange}
              placeholder="Ej: TASK-001"
              style={styles.input}
            />
          </div>

          <div style={styles.formGroup}>
            <label htmlFor="nombre" style={styles.label}>Nombre</label>
            <input
              type="text"
              id="nombre"
              name="nombre"
              value={task.nombre}
              onChange={handleChange}
              placeholder="Ej: Implementar login"
              style={styles.input}
            />
          </div>

          <div style={styles.formGroup}>
            <label htmlFor="descripcion" style={styles.label}>Descripción</label>
            <textarea
              id="descripcion"
              name="descripcion"
              value={task.descripcion}
              onChange={handleChange}
              placeholder="Describe los detalles de la tarea..."
              style={styles.textarea}
            />
          </div>

          <button onClick={handleSubmit} style={styles.button}>
            Crear Tarea
          </button>
        </div>

        <div style={styles.tasksList}>
          <h2 style={styles.h2}>Tareas Creadas ({tasks.length})</h2>
          
          {tasks.length === 0 ? (
            <div style={styles.emptyState}>No hay tareas creadas aún</div>
          ) : (
            tasks.map((t, index) => (
              <div key={index} style={styles.taskItem}>
                <div style={styles.taskId}>{t.id}</div>
                <div style={styles.taskName}>{t.nombre}</div>
                <div style={styles.taskDescription}>{t.descripcion}</div>
              </div>
            ))
          )}
        </div>
      </div>
    </div>
  );
}

const styles = {
  body: {
    fontFamily: "'Segoe UI', Tahoma, Geneva, Verdana, sans-serif",
    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    minHeight: '100vh',
    padding: '40px 20px'
  },
  container: {
    maxWidth: '600px',
    margin: '0 auto'
  },
  card: {
    background: 'white',
    borderRadius: '12px',
    boxShadow: '0 10px 30px rgba(0, 0, 0, 0.2)',
    padding: '40px',
    marginBottom: '30px'
  },
  h1: {
    color: '#333',
    marginBottom: '30px',
    fontSize: '28px'
  },
  formGroup: {
    marginBottom: '25px'
  },
  label: {
    display: 'block',
    color: '#555',
    fontWeight: '600',
    marginBottom: '8px',
    fontSize: '14px'
  },
  input: {
    width: '100%',
    padding: '12px 15px',
    border: '2px solid #e0e0e0',
    borderRadius: '8px',
    fontSize: '15px',
    transition: 'border-color 0.3s',
    fontFamily: 'inherit'
  },
  textarea: {
    width: '100%',
    padding: '12px 15px',
    border: '2px solid #e0e0e0',
    borderRadius: '8px',
    fontSize: '15px',
    transition: 'border-color 0.3s',
    fontFamily: 'inherit',
    resize: 'vertical',
    minHeight: '100px'
  },
  button: {
    width: '100%',
    padding: '14px',
    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    color: 'white',
    border: 'none',
    borderRadius: '8px',
    fontSize: '16px',
    fontWeight: '600',
    cursor: 'pointer',
    transition: 'transform 0.2s, box-shadow 0.2s'
  },
  tasksList: {
    background: 'white',
    borderRadius: '12px',
    boxShadow: '0 10px 30px rgba(0, 0, 0, 0.2)',
    padding: '40px'
  },
  h2: {
    color: '#333',
    marginBottom: '20px',
    fontSize: '24px'
  },
  taskItem: {
    background: '#f8f9fa',
    borderLeft: '4px solid #667eea',
    borderRadius: '8px',
    padding: '20px',
    marginBottom: '15px',
    transition: 'transform 0.2s'
  },
  taskId: {
    display: 'inline-block',
    background: '#667eea',
    color: 'white',
    padding: '4px 12px',
    borderRadius: '20px',
    fontSize: '12px',
    fontWeight: '600',
    marginBottom: '10px'
  },
  taskName: {
    color: '#333',
    fontSize: '18px',
    fontWeight: '600',
    marginBottom: '8px'
  },
  taskDescription: {
    color: '#666',
    lineHeight: '1.6'
  },
  emptyState: {
    textAlign: 'center',
    color: '#999',
    padding: '40px'
  }
};

```

# sistemaInformacion
tarea practica
package negocio;

public class CLIENTE {

    datos.DCCLIENTE datos = new datos.DCCLIENTE();

    public CLIENTE() {
    }

    public void registrarcliente(String nombre, String apellido, char sexo)  {
        datos.setNombre(nombre);
        datos.setApellido(apellido);
        datos.setSexo(sexo);
        datos.registrarCliente();
        
        System.out.println("datos" + nombre + apellido + sexo);
    }
}


package datos;

public class DCCLIENTE {
    private String nombre;
    private String apellido;
    private char sexo;
    
    DConexion con = new DConexion();

    public void setApellido(String apellido) {
        this.apellido = apellido;
    }

    public void setSexo(char sexo) {
        this.sexo = sexo;
    }
    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    
    
    public void registrarCliente() throws Exception {
        String sql = "insert into cliente value('"+this.nombre+"', '"+this.apellido+"', '"+this.sexo+"')";
        con.insertDate(sql);
        //conectar
        //sentencia sql
        //desconectar
        System.err.println("dato"+this.nombre+this.apellido+this.sexo);
    }
    
    
}

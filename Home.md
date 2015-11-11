Welcome to the casos-de-uso wiki!

tablas
create table cliente(
id_usuario integer primary key auto_increment, 
nombre varchar(120), 
apellido_paterno varchar(120),
email varchar(120)
);

create table destino(
id_destino integer primary key auto_increment,
id_usuario integer,
ciudad varchar(120),
hotel varchar(120),
num_personas int,
constraint fk_id_usuario foreign key (id_usuario) references cliente(id_usuario)
);

create table tarjeta(
id_tarjeta integer primary key auto_increment,
id_destino integer,
nombre_tarjeta varchar (120),
saldo float,
numero_tarjeta integer,
constraint fk_id_destino foreign key (id_destino) references destino(id_destino)
);
__----------------------------
tarjeta

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

import java.io.Serializable;
import javax.persistence.Basic;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
//import javax.persistence.NamedQueries;
//import javax.persistence.NamedQuery;
import javax.persistence.Table;

/**
 *
 * @author alfonsogalvanmadera
 */
@Entity
@Table(name = "tarjeta")

public class Tarjeta implements Serializable {
    private static final long serialVersionUID = 1L;
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Basic(optional = false)
    @Column(name = "id_tarjeta")
    private Integer idTarjeta;
    @Column(name = "nombre_tarjeta")
    private String nombreTarjeta;
    // @Max(value=?)  @Min(value=?)//if you know range of your decimal fields consider using these annotations to enforce field validation
    @Column(name = "saldo")
    private Float saldo;
    @Column(name = "numero_tarjeta")
    private Integer numeroTarjeta;
    @JoinColumn(name = "id_destino", referencedColumnName = "id_destino")
    @ManyToOne
    private Destino idDestino;

    public Tarjeta() {
    }

    public Tarjeta(Integer idTarjeta) {
        this.idTarjeta = idTarjeta;
    }

    public Integer getIdTarjeta() {
        return idTarjeta;
    }

    public void setIdTarjeta(Integer idTarjeta) {
        this.idTarjeta = idTarjeta;
    }

    public String getNombreTarjeta() {
        return nombreTarjeta;
    }

    public void setNombreTarjeta(String nombreTarjeta) {
        this.nombreTarjeta = nombreTarjeta;
    }

    public Float getSaldo() {
        return saldo;
    }

    public void setSaldo(Float saldo) {
        this.saldo = saldo;
    }

    public Integer getNumeroTarjeta() {
        return numeroTarjeta;
    }

    public void setNumeroTarjeta(Integer numeroTarjeta) {
        this.numeroTarjeta = numeroTarjeta;
    }

    public Destino getIdDestino() {
        return idDestino;
    }

    public void setIdDestino(Destino idDestino) {
        this.idDestino = idDestino;
    }

    @Override
    public int hashCode() {
        int hash = 0;
        hash += (idTarjeta != null ? idTarjeta.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object object) {
        // TODO: Warning - this method won't work in the case the id fields are not set
        if (!(object instanceof Tarjeta)) {
            return false;
        }
        Tarjeta other = (Tarjeta) object;
        if ((this.idTarjeta == null && other.idTarjeta != null) || (this.idTarjeta != null && !this.idTarjeta.equals(other.idTarjeta))) {
            return false;
        }
        return true;
    }

    @Override
    public String toString() {
        return "org.unitec.casosdeuso.Tarjeta[ idTarjeta=" + idTarjeta + " ]";
    }
    
}
-----------------------

servlet reservacion
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 *
 * @author alfonsogalvanmadera
 */
public class ServletReservacion extends HttpServlet {

    /**
     * Processes requests for both HTTP <code>GET</code> and <code>POST</code>
     * methods.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        try {
            response.setContentType("text/html;charset=UTF-8");
            PrintWriter out = response.getWriter();
            
            DAOReservacion dao=new DAOReservacion();
            
            Cliente c = new Cliente();
            Destino d = new Destino();
            Tarjeta t = new Tarjeta();
            
            c.setNombre("Juan");
            c.setApellidoPaterno("Campos");
            c.setEmail("rapidclimategmail.com");
            d.setCiudad("Huatulco");
            d.setHotel("hotel Bahías Huatulco");
            d.setNumPersonas(2);          
            t.setNombreTarjeta("tarjeta de nómina Banamex ");
            t.setSaldo(120000f);
            t.setNumeroTarjeta(123456789);
            
            dao.guardarReservacion(c, d, t);
            ArrayList<Cliente> clientes=dao.buscarTodos();
            
        } catch (Exception e) {
        }
        
       
    }

}
-------------------
reservacion

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

/**
 *
 * @author alfonsogalvanmadera
 */
public class Reservacion {
    private Cliente clientesito;
    private Destino destinito;
    private Tarjeta tarjetucha;

    public Cliente getClientesito() {
        return clientesito;
    }

    public void setClientesito(Cliente clientesito) {
        this.clientesito = clientesito;
    }

    public Destino getDestinito() {
        return destinito;
    }

    public void setDestinito(Destino destinito) {
        this.destinito = destinito;
    }

    public Tarjeta getTarjetucha() {
        return tarjetucha;
    }

    public void setTarjetucha(Tarjeta tarjetucha) {
        this.tarjetucha = tarjetucha;
    }
    
    
}

----------------

hibernate
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

import org.hibernate.cfg.AnnotationConfiguration;
import org.hibernate.SessionFactory;

/**
 * Hibernate Utility class with a convenient method to get Session Factory
 * object.
 *
 * @author alfonsogalvanmadera
 */
public class HibernateUtilidades {

    private static final SessionFactory sessionFactory;
    
    static {
        try {
            // Create the SessionFactory from standard (hibernate.cfg.xml) 
            // config file.
            sessionFactory = new AnnotationConfiguration().configure().buildSessionFactory();
        } catch (Throwable ex) {
            // Log the exception. 
            System.err.println("Initial SessionFactory creation failed." + ex);
            throw new ExceptionInInitializerError(ex);
        }
    }
    
    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
}
---------------
destino

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

import java.io.Serializable;
import java.util.Collection;
import javax.persistence.Basic;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
//import javax.persistence.NamedQueries;
//import javax.persistence.NamedQuery;
import javax.persistence.OneToMany;
import javax.persistence.Table;

/**
 *
 * @author alfonsogalvanmadera
 */
@Entity
@Table(name = "destino")

public class Destino implements Serializable {
    private static final long serialVersionUID = 1L;
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Basic(optional = false)
    @Column(name = "id_destino")
    private Integer idDestino;
    @Column(name = "ciudad")
    private String ciudad;
    @Column(name = "hotel")
    private String hotel;
    @Column(name = "num_personas")
    private Integer numPersonas;
    @JoinColumn(name = "id_usuario", referencedColumnName = "id_usuario")
    @ManyToOne
    private Cliente idUsuario;
    @OneToMany(mappedBy = "idDestino")
    private Collection<Tarjeta> tarjetaCollection;

    public Destino() {
    }

    public Destino(Integer idDestino) {
        this.idDestino = idDestino;
    }

    public Integer getIdDestino() {
        return idDestino;
    }

    public void setIdDestino(Integer idDestino) {
        this.idDestino = idDestino;
    }

    public String getCiudad() {
        return ciudad;
    }

    public void setCiudad(String ciudad) {
        this.ciudad = ciudad;
    }

    public String getHotel() {
        return hotel;
    }

    public void setHotel(String hotel) {
        this.hotel = hotel;
    }

    public Integer getNumPersonas() {
        return numPersonas;
    }

    public void setNumPersonas(Integer numPersonas) {
        this.numPersonas = numPersonas;
    }

    public Cliente getIdUsuario() {
        return idUsuario;
    }

    public void setIdUsuario(Cliente idUsuario) {
        this.idUsuario = idUsuario;
    }

    public Collection<Tarjeta> getTarjetaCollection() {
        return tarjetaCollection;
    }

    public void setTarjetaCollection(Collection<Tarjeta> tarjetaCollection) {
        this.tarjetaCollection = tarjetaCollection;
    }

    @Override
    public int hashCode() {
        int hash = 0;
        hash += (idDestino != null ? idDestino.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object object) {
        // TODO: Warning - this method won't work in the case the id fields are not set
        if (!(object instanceof Destino)) {
            return false;
        }
        Destino other = (Destino) object;
        if ((this.idDestino == null && other.idDestino != null) || (this.idDestino != null && !this.idDestino.equals(other.idDestino))) {
            return false;
        }
        return true;
    }

    @Override
    public String toString() {
        return "org.unitec.casosdeuso.Destino[ idDestino=" + idDestino + " ]";
    }
    
}

-------------------------

dao

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

import java.util.ArrayList;
import org.hibernate.Hibernate;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.criterion.Restrictions;

/**
 *
 * @author alfonsogalvanmadera
 */
public class DAOReservacion {
    private static SessionFactory sesionFactory;
    private static Session sesion;
    private static Transaction tranza;
    
    public DAOReservacion(){
        sesionFactory=HibernateUtilidades.getSessionFactory();
        sesion=sesionFactory.openSession();
        tranza=sesion.beginTransaction();  
    }
    
    public void cerrarTodo(){
        tranza.commit();
        sesion.close();
    }
    
    public void guardarReservacion(Cliente c,Destino d, Tarjeta t)throws Exception{
        sesion.save(c);
        sesion.save(d);
        sesion.save(t);
        cerrarTodo();
    }
    
    
   public ArrayList<Cliente> buscarTodos()throws Exception{
        ArrayList<Cliente> clientesuchos=( ArrayList<Cliente>)sesion.createCriteria(Cliente.class).list();
        cerrarTodo();
        return clientesuchos;
    }
    /*
   public ArrayList<Reservacion> buscarTodosRe()throws Exception{
        ArrayList<Reservacion> reserva=( ArrayList<Reservacion>)sesion.createCriteria(Reservacion.class).list();
        cerrarTodo();
        return reserva;
    }
   */
   
   public Cliente buscarPorId (Integer id)throws Exception{
        Cliente a=(Cliente) sesion.createCriteria(Cliente.class).add(Restrictions.idEq(id)).uniqueResult();
        cerrarTodo();
        return a;
    }
     
}
-----------
reservacion

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package org.unitec.casosdeuso;

import java.io.Serializable;
import java.util.Collection;
import javax.persistence.Basic;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
//import javax.persistence.NamedQueries;
//import javax.persistence.NamedQuery;
import javax.persistence.OneToMany;
import javax.persistence.Table;

/**
 *
 * @author alfonsogalvanmadera
 */
@Entity
@Table(name = "cliente")
public class Cliente implements Serializable {
    private static final long serialVersionUID = 1L;
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Basic(optional = false)
    @Column(name = "id_usuario")
    private Integer idUsuario;
    @Column(name = "nombre")
    private String nombre;
    @Column(name = "apellido_paterno")
    private String apellidoPaterno;
    @Column(name = "email")
    private String email;
    @OneToMany(mappedBy = "idUsuario")
    private Collection<Destino> destinoCollection;

    public Cliente() {
    }

    public Cliente(Integer idUsuario) {
        this.idUsuario = idUsuario;
    }

    public Integer getIdUsuario() {
        return idUsuario;
    }

    public void setIdUsuario(Integer idUsuario) {
        this.idUsuario = idUsuario;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getApellidoPaterno() {
        return apellidoPaterno;
    }

    public void setApellidoPaterno(String apellidoPaterno) {
        this.apellidoPaterno = apellidoPaterno;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Collection<Destino> getDestinoCollection() {
        return destinoCollection;
    }

    public void setDestinoCollection(Collection<Destino> destinoCollection) {
        this.destinoCollection = destinoCollection;
    }

    @Override
    public int hashCode() {
        int hash = 0;
        hash += (idUsuario != null ? idUsuario.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object object) {
        // TODO: Warning - this method won't work in the case the id fields are not set
        if (!(object instanceof Cliente)) {
            return false;
        }
        Cliente other = (Cliente) object;
        if ((this.idUsuario == null && other.idUsuario != null) || (this.idUsuario != null && !this.idUsuario.equals(other.idUsuario))) {
            return false;
        }
        return true;
    }

    @Override
    public String toString() {
        return "org.unitec.casosdeuso.Cliente[ idUsuario=" + idUsuario + " ]";
    }
    
}
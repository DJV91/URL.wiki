package satu.controladores;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.Serializable;
import java.net.URL;
import java.net.URLConnection;
import java.nio.charset.Charset;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;
import javax.annotation.PostConstruct;
import javax.faces.bean.ManagedBean;
import javax.faces.bean.ViewScoped;
import javax.faces.context.FacesContext;
import javax.sound.midi.Soundbank;
import org.primefaces.context.RequestContext;
import org.primefaces.json.JSONArray;
import org.primefaces.json.JSONObject;
import satu.entidades.Edispositivo;
import satu.modelo.Mdispositivo;

@ManagedBean
@ViewScoped
public class Cmonitoreo2 implements Serializable {

    private ArrayList<String> lstBuses = new ArrayList<>();
    private Map<Integer, String> datos = new HashMap<>();
    private ArrayList<JSONObject> lstBusesJson = new ArrayList<>();
    private ArrayList<Edispositivo> lstDispositivos = new ArrayList<>();
    private Edispositivo camara = new Edispositivo();
    private String jsonString;
    private String idBus;
    private String placa;
    private String firstIp;
    private String firstPort;
    private Double lat;
    private Double lg;
    private String url = "ftp://192.168.0.122/";

    public Cmonitoreo2() {
        llenarBuseApi();

    }

    public void reinitRepo() {
        url = "ftp://192.168.0.122/";
    }

    public void llenarBuseApi() {
        String jsonString = llamarURL("https://gpssaucinc.azurewebsites.net/api/Vehiculo/all");
        try {
            JSONArray jsonArray = new JSONArray(jsonString);
            for (int i = 0; i < jsonArray.length(); i++) {
                JSONObject jsonObject = jsonArray.getJSONObject(i);
                lstBusesJson.add(jsonArray.getJSONObject(i));
                lstBuses.add(jsonArray.getJSONObject(i).getString("Placa"));
            }
            for (int j = 0; j < lstBuses.size(); j++) {
                System.out.println("bus: " + lstBuses.get(j));
            }
        } catch (Exception e) {
            System.out.println("llenar buses desde la Api dice: " + e.getMessage());
        }
    }

    public void buscarBus() {
        System.out.println("bus seleccionado: " + placa);
        try {
            System.out.println("dimension lstBusesJson: " + lstBusesJson.size());
            for (int i = 0; i < lstBusesJson.size(); i++) {
                System.out.println("incrementador: " + i);
                if (placa.equals(lstBusesJson.get(i).getString("Placa"))) {
                    System.out.println("Id: " + lstBusesJson.get(i).getInt("VehiculoId"));

                    String url2 = "https://gpssaucinc.azurewebsites.net/api/Vehiculo/" + String.valueOf(lstBusesJson.get(i).getInt("VehiculoId"));
                    jsonString = llamarURL(url2);

                    String test = "[" + jsonString + "]";
                    JSONArray jsonArray2 = new JSONArray(test);
                    JSONObject jsonObject2 = jsonArray2.getJSONObject(0);
                    System.out.println("objeto obtenido:" + jsonObject2);
                    lat = jsonObject2.getDouble("Lat");
                    lg = jsonObject2.getDouble("Log");
                    System.out.println("latitud: " + lat + " Longitud: " + lg);
                    RequestContext requestContext = RequestContext.getCurrentInstance();
                    requestContext.execute("recibirParametros('" + lat + "','" + lg + "')");
                    i = lstBusesJson.size();
                }
            }

            System.out.println("<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>><<<");
            System.out.println("testeo de obtener cámaras");
            this.cObtenerCamaras();
            System.out.println("<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>><<<");

        } catch (Exception e) {
            System.out.println(" public void buscarBus() dice: " + e.getMessage());
        }

    }

    public void cObtenerCamaras() {
        try {
            this.lstDispositivos = Mdispositivo.mObtenerCamarasDadoBus(placa);
            System.out.println("Numero de cámras que tiene el bus: " + lstDispositivos.size());
            this.firstIp = lstDispositivos.get(0).getStrIpAddress();
            this.firstPort = lstDispositivos.get(0).getStrPuerto();
        } catch (Exception e) {
            System.out.println(" public void cObtenerCamaras() dice: " + e.getMessage());
            this.lstDispositivos = new ArrayList<>();
            firstIp = new String();
            firstPort = new String();
            System.out.println("Dimensión lista cámaras: " + lstDispositivos.size());
            System.out.println("Pirmer puerto: " + firstPort);
            System.out.println("Primera Ip: " + firstIp);
        }
    }

    @PostConstruct
    public void cAsignarCamaras() {
        try {
            System.out.println("Camara seleccionada: " + camara.getStrDescripcion()+"ip: "+camara.getStrIpAddress());
            this.firstIp = camara.getStrIpAddress();
            this.firstPort = camara.getStrPuerto();
        } catch (Exception e) {
            System.out.println("public void cAsignarCamaras() dice: " + e.getMessage());
        }
    }

    public static String llamarURL(String myURL) {
        System.out.println("Requested URL:" + myURL);
        StringBuilder sb = new StringBuilder();
        URLConnection urlConn = null;
        InputStreamReader in = null;
        try {
            URL url = new URL(myURL);
            urlConn = url.openConnection();
            if (urlConn != null) {
                urlConn.setReadTimeout(60 * 1000);
            }
            if (urlConn != null && urlConn.getInputStream() != null) {
                in = new InputStreamReader(urlConn.getInputStream(),
                        Charset.defaultCharset());
                BufferedReader bufferedReader = new BufferedReader(in);
                if (bufferedReader != null) {
                    int cp;
                    while ((cp = bufferedReader.read()) != -1) {
                        sb.append((char) cp);
                    }
                    bufferedReader.close();
                }
            }
            in.close();
        } catch (Exception e) {
            throw new RuntimeException("Exception mientras se llamaba la URL:" + myURL, e);
        }

        return sb.toString();
    }

    /*
     **** getters y setters
     */
    public ArrayList<String> getLstBuses() {
        return lstBuses;
    }

    public void setLstBuses(ArrayList<String> lstBuses) {
        this.lstBuses = lstBuses;
    }

    public String getIdBus() {
        return idBus;
    }

    public void setIdBus(String idBus) {
        this.idBus = idBus;
    }

    public String getPlaca() {
        return placa;
    }

    public void setPlaca(String placa) {
        this.placa = placa;
    }

    public Map<Integer, String> getDatos() {
        return datos;
    }

    public void setDatos(Map<Integer, String> datos) {
        this.datos = datos;
    }

    public ArrayList<JSONObject> getLstBusesJson() {
        return lstBusesJson;
    }

    public void setLstBusesJson(ArrayList<JSONObject> lstBusesJson) {
        this.lstBusesJson = lstBusesJson;
    }

    public ArrayList<Edispositivo> getLstDispositivos() {
        return lstDispositivos;
    }

    public void setLstDispositivos(ArrayList<Edispositivo> lstDispositivos) {
        this.lstDispositivos = lstDispositivos;
    }

    public String getJsonString() {
        return jsonString;
    }

    public void setJsonString(String jsonString) {
        this.jsonString = jsonString;
    }

    public String getFirstIp() {
        return firstIp;
    }

    public void setFirstIp(String firstIp) {
        this.firstIp = firstIp;
    }

    public String getFirstPort() {
        return firstPort;
    }

    public void setFirstPort(String firstPort) {
        this.firstPort = firstPort;
    }

    public Edispositivo getCamara() {
        return camara;
    }

    public void setCamara(Edispositivo camara) {
        this.camara = camara;
    }

    public Double getLat() {
        return lat;
    }

    public void setLat(Double lat) {
        this.lat = lat;
    }

    public Double getLg() {
        return lg;
    }

    public void setLg(Double lg) {
        this.lg = lg;
    }

    public String getUrl() {
        return url;
    }

    public void setUrl(String url) {
        this.url = url;
    }

}
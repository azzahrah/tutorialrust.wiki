```
package spike;

import java.io.File;
import java.io.IOException;
import java.net.URL;
import java.util.HashMap;

import org.apache.commons.lang3.SystemUtils;
import org.geotools.data.DataStore;
import org.geotools.data.DataStoreFinder;
import org.geotools.data.collection.SpatialIndexFeatureCollection;
import org.geotools.data.simple.SimpleFeatureCollection;
import org.geotools.data.simple.SimpleFeatureIterator;
import org.geotools.factory.CommonFactoryFinder;
import org.geotools.util.URLs;
import org.locationtech.jts.geom.Coordinate;
import org.locationtech.jts.geom.GeometryFactory;
import org.locationtech.jts.geom.Point;
import org.opengis.feature.simple.SimpleFeature;
import org.opengis.feature.type.Name;
import org.opengis.filter.Filter;
import org.opengis.filter.FilterFactory2;

public class SimpleGeoCoder {
  SpatialIndexFeatureCollection countries;
  private String defaultGeom;
  final static FilterFactory2 ff = CommonFactoryFinder.getFilterFactory2();
  final static public String countryFile = "/data/natural_earth/10m_cultural/ne_10m_admin_0_countries.shp";

  public SimpleGeoCoder() throws IOException {
    URL countryURL = URLs.fileToUrl(new File(this.countryFile));
    HashMap<String, Object> params = new HashMap<>();
    params.put("url", countryURL);
    DataStore ds = DataStoreFinder.getDataStore(params);
    if (ds == null) {
      throw new IOException("couldn't open " + params.get("url"));
    }
    Name name = ds.getNames().get(0);
    defaultGeom = ds.getSchema(name).getGeometryDescriptor().getLocalName();
    System.out.println(defaultGeom);
    this.countries = new SpatialIndexFeatureCollection(ds.getFeatureSource(name).getFeatures());
  }

  public SimpleFeatureCollection lookup(Point p) {
    Filter f = ff.contains(ff.property(defaultGeom), ff.literal(p));

    return this.countries.subCollection(f);
  }

  public static void main(String[] args) throws IOException {


    System.out.println(SystemUtils.JAVA_RUNTIME_VERSION);
    GeometryFactory gf = new GeometryFactory();
    SimpleGeoCoder geocoder = new SimpleGeoCoder();
    Point london = gf.createPoint(new Coordinate(0.0, 51.0));
    SimpleFeatureCollection features = geocoder.lookup(london);
    SimpleFeatureIterator itr = features.features();
    try {
      while (itr.hasNext()) {
        SimpleFeature f = itr.next();
        System.out.println(f.getAttribute("name"));
      }
    } finally {
      itr.close();
    }
  }
}

```
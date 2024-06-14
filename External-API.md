 # 2.Get Requst weatherRoute.js

**API**
 localhost:4400/Green_Thumb/weather/Nablus    
***
  

**Response**
````
{
    "coord": {
        "lon": 35.2544,
        "lat": 32.2211
    },
    "weather": [
        {
            "id": 800,
            "main": "Clear",
            "description": "clear sky",
            "icon": "01d"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 301.4,
        "feels_like": 300.97,
        "temp_min": 301.4,
        "temp_max": 302.72,
        "pressure": 1008,
        "humidity": 39,
        "sea_level": 1008,
        "grnd_level": 950
    },
    "visibility": 10000,
    "wind": {
        "speed": 2.32,
        "deg": 277,
        "gust": 2.52
    },
    "clouds": {
        "all": 0
    },
    "dt": 1718383039,
    "sys": {
        "type": 2,
        "id": 2039429,
        "country": "PS",
        "sunrise": 1718332319,
        "sunset": 1718383605
    },
    "timezone": 10800,
    "id": 282615,
    "name": "Nablus",
    "cod": 200
}
````


# 2.Get SoilInfo Route.js
**API**
http://localhost:4400/Green_Thumb/SoilInfo/layers 
***
  

**Response**
````
{
    "property": {
        "aluminium_extractable": {
            "description": "Aluminium, extractable",
            "theme": "Soil chemical properties",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "bulk_density": {
            "description": "Bulk density, <2mm fraction",
            "theme": "Soil physical properties and landscape",
            "unit": "g/cc",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "calcium_extractable": {
            "description": "Calcium, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "carbon_organic": {
            "description": "Carbon, organic",
            "theme": "Soil chemical properties",
            "unit": "g/kg",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "carbon_total": {
            "description": "Carbon, total",
            "theme": "Soil chemical properties",
            "unit": "g/kg",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "clay_content": {
            "description": "Clay content",
            "theme": "Soil physical properties and landscape",
            "unit": "%",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "crop_cover_2015": {
            "description": "Cropland (2015)",
            "theme": "Agronomy information",
            "unit": "%",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "crop_cover_2016": {
            "description": "Cropland (2016)",
            "theme": "Agronomy information",
            "unit": "%",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "crop_cover_2017": {
            "description": "Cropland (2017)",
            "theme": "Agronomy information",
            "unit": "%",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "crop_cover_2018": {
            "description": "Cropland (2018)",
            "theme": "Agronomy information",
            "unit": "%",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "crop_cover_2019": {
            "description": "Cropland (2019)",
            "theme": "Agronomy information",
            "unit": "%",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "bedrock_depth": {
            "description": "Depth to bedrock",
            "theme": "Soil physical properties and landscape",
            "unit": "cm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-200",
                    "0-200"
                ]
            }
        },
        "cation_exchange_capacity": {
            "description": "Effective Cation Exchange Capacity",
            "theme": "Soil chemical properties",
            "unit": "cmol(+)/kg",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "fcc": {
            "description": "Fertility Capability Classification",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-50"
                ]
            }
        },
        "iron_extractable": {
            "description": "Iron, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "land_cover_2015": {
            "description": "Land Cover (2015)",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "land_cover_2016": {
            "description": "Land Cover (2016)",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "land_cover_2017": {
            "description": "Land Cover (2017)",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "land_cover_2018": {
            "description": "Land Cover (2018)",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "land_cover_2019": {
            "description": "Land Cover (2019)",
            "theme": "Agronomy information",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "magnesium_extractable": {
            "description": "Magnesium, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "nitrogen_total": {
            "description": "Nitrogen, total",
            "theme": "Soil chemical properties",
            "unit": "g/kg",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "phosphorous_extractable": {
            "description": "Phosphorus, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "potassium_extractable": {
            "description": "Potassium, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "sand_content": {
            "description": "Sand content",
            "theme": "Soil physical properties and landscape",
            "unit": "%",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "silt_content": {
            "description": "Silt content",
            "theme": "Soil physical properties and landscape",
            "unit": "%",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "slope_angle": {
            "description": "Slope Angle",
            "theme": "Soil physical properties and landscape",
            "unit": "°",
            "uncertainty": false,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0"
                ]
            }
        },
        "stone_content": {
            "description": "Stone content",
            "theme": "Soil physical properties and landscape",
            "unit": "%",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "sulphur_extractable": {
            "description": "Sulphur, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "texture_class": {
            "description": "USDA Texture Class",
            "theme": "Soil physical properties and landscape",
            "unit": null,
            "uncertainty": false,
            "value": {
                "type": "string"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "zinc_extractable": {
            "description": "Zinc, extractable",
            "theme": "Soil nutrients",
            "unit": "ppm",
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        },
        "ph": {
            "description": "pH",
            "theme": "Soil chemical properties",
            "unit": null,
            "uncertainty": true,
            "value": {
                "type": "float"
            },
            "depths": {
                "unit": "cm",
                "values": [
                    "0-20",
                    "20-50"
                ]
            }
        }
    }
}
````
# 2.Get PestInfo Route.js
**API**
http://localhost:4400/Green_Thumb/PestInfo/Aphid
***
  

**Response**
````
{
    "offset": 0,
    "limit": 20,
    "endOfRecords": false,
    "count": 2252,
    "results": [
        {
            "key": 220886980,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886940,
            "parent": "Clitellata",
            "kingdom": "Animalia",
            "phylum": "Annelida",
            "order": "undefined",
            "kingdomKey": 220886807,
            "phylumKey": 220886891,
            "classKey": 220886940,
            "orderKey": 220886980,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886807": "Animalia",
                "220886891": "Annelida",
                "220886940": "Clitellata"
            },
            "synonym": false,
            "class": "Clitellata"
        },
        {
            "key": 220886888,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886887,
            "parent": "undefined",
            "kingdom": "Animalia",
            "phylum": "Phoronida",
            "order": "undefined",
            "kingdomKey": 220886807,
            "phylumKey": 220886885,
            "classKey": 220886887,
            "orderKey": 220886888,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886807": "Animalia",
                "220886885": "Phoronida",
                "220886887": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884237,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884236,
            "parent": "Cercozoa",
            "kingdom": "Chromista",
            "phylum": "Cercozoa",
            "kingdomKey": 220884160,
            "phylumKey": 220884236,
            "classKey": 220884237,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "CLASS",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884160": "Chromista",
                "220884236": "Cercozoa"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884760,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884743,
            "parent": "Gastropoda",
            "kingdom": "Animalia",
            "phylum": "Mollusca",
            "order": "undefined",
            "kingdomKey": 220884126,
            "phylumKey": 220884742,
            "classKey": 220884743,
            "orderKey": 220884760,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884126": "Animalia",
                "220884742": "Mollusca",
                "220884743": "Gastropoda"
            },
            "synonym": false,
            "class": "Gastropoda"
        },
        {
            "key": 220886875,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886870,
            "parent": "Sordariomycetes",
            "kingdom": "Fungi",
            "phylum": "Ascomycota",
            "order": "undefined",
            "kingdomKey": 220886844,
            "phylumKey": 220886869,
            "classKey": 220886870,
            "orderKey": 220886875,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886844": "Fungi",
                "220886869": "Ascomycota",
                "220886870": "Sordariomycetes"
            },
            "synonym": false,
            "class": "Sordariomycetes"
        },
        {
            "key": 220886887,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886885,
            "parent": "Phoronida",
            "kingdom": "Animalia",
            "phylum": "Phoronida",
            "kingdomKey": 220886807,
            "phylumKey": 220886885,
            "classKey": 220886887,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "CLASS",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886807": "Animalia",
                "220886885": "Phoronida"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220887014,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220887013,
            "parent": "undefined",
            "kingdom": "Viruses",
            "phylum": "undefined",
            "kingdomKey": 220886993,
            "phylumKey": 220887013,
            "classKey": 220887014,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "CLASS",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886993": "Viruses",
                "220887013": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884542,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884525,
            "parent": "Viruses",
            "kingdom": "Viruses",
            "phylum": "undefined",
            "kingdomKey": 220884525,
            "phylumKey": 220884542,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "PHYLUM",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884525": "Viruses"
            },
            "synonym": false
        },
        {
            "key": 220914045,
            "datasetKey": "7b091962-fdb2-49eb-9bfb-7d66561f1a8a",
            "parentKey": 220914043,
            "parent": "Polychaeta",
            "kingdom": "Animalia",
            "phylum": "Annelida",
            "order": "undefined",
            "kingdomKey": 220914012,
            "phylumKey": 220914042,
            "classKey": 220914043,
            "orderKey": 220914045,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220914012": "Animalia",
                "220914042": "Annelida",
                "220914043": "Polychaeta"
            },
            "synonym": false,
            "class": "Polychaeta"
        },
        {
            "key": 220886905,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886904,
            "parent": "Rhizophydiales",
            "kingdom": "Fungi",
            "phylum": "Chytridiomycota",
            "order": "Rhizophydiales",
            "family": "undefined",
            "kingdomKey": 220886844,
            "phylumKey": 220886902,
            "classKey": 220886903,
            "orderKey": 220886904,
            "familyKey": 220886905,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "FAMILY",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886844": "Fungi",
                "220886902": "Chytridiomycota",
                "220886903": "Chytridiomycetes",
                "220886904": "Rhizophydiales"
            },
            "synonym": false,
            "class": "Chytridiomycetes"
        },
        {
            "key": 220887397,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220887396,
            "parent": "Symphyla",
            "kingdom": "Animalia",
            "phylum": "Arthropoda",
            "order": "undefined",
            "kingdomKey": 220886807,
            "phylumKey": 220887319,
            "classKey": 220887396,
            "orderKey": 220887397,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886807": "Animalia",
                "220887319": "Arthropoda",
                "220887396": "Symphyla"
            },
            "synonym": false,
            "class": "Symphyla"
        },
        {
            "key": 220884238,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884237,
            "parent": "undefined",
            "kingdom": "Chromista",
            "phylum": "Cercozoa",
            "order": "undefined",
            "kingdomKey": 220884160,
            "phylumKey": 220884236,
            "classKey": 220884237,
            "orderKey": 220884238,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884160": "Chromista",
                "220884236": "Cercozoa",
                "220884237": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884617,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884615,
            "parent": "Tetraphyllidea",
            "kingdom": "Animalia",
            "phylum": "Platyhelminthes",
            "order": "Tetraphyllidea",
            "family": "undefined",
            "kingdomKey": 220884126,
            "phylumKey": 220884590,
            "classKey": 220884607,
            "orderKey": 220884615,
            "familyKey": 220884617,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "FAMILY",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884126": "Animalia",
                "220884590": "Platyhelminthes",
                "220884607": "Cestoda",
                "220884615": "Tetraphyllidea"
            },
            "synonym": false,
            "class": "Cestoda"
        },
        {
            "key": 220884545,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884542,
            "parent": "undefined",
            "kingdom": "Viruses",
            "phylum": "undefined",
            "kingdomKey": 220884525,
            "phylumKey": 220884542,
            "classKey": 220884545,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "CLASS",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884525": "Viruses",
                "220884542": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884546,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884545,
            "parent": "undefined",
            "kingdom": "Viruses",
            "phylum": "undefined",
            "order": "undefined",
            "kingdomKey": 220884525,
            "phylumKey": 220884542,
            "classKey": 220884545,
            "orderKey": 220884546,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884525": "Viruses",
                "220884542": "undefined",
                "220884545": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220886988,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886986,
            "parent": "Phyllopharyngea",
            "kingdom": "Protozoa",
            "phylum": "Ciliophora",
            "order": "undefined",
            "kingdomKey": 220886982,
            "phylumKey": 220886984,
            "classKey": 220886986,
            "orderKey": 220886988,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886982": "Protozoa",
                "220886984": "Ciliophora",
                "220886986": "Phyllopharyngea"
            },
            "synonym": false,
            "class": "Phyllopharyngea"
        },
        {
            "key": 220886895,
            "datasetKey": "6baf6a53-c106-40fb-bbde-f6d4e4051513",
            "parentKey": 220886893,
            "parent": "Polychaeta",
            "kingdom": "Animalia",
            "phylum": "Annelida",
            "order": "undefined",
            "kingdomKey": 220886807,
            "phylumKey": 220886891,
            "classKey": 220886893,
            "orderKey": 220886895,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220886807": "Animalia",
                "220886891": "Annelida",
                "220886893": "Polychaeta"
            },
            "synonym": false,
            "class": "Polychaeta"
        },
        {
            "key": 220885379,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220885243,
            "parent": "Coleoptera",
            "kingdom": "Animalia",
            "phylum": "Arthropoda",
            "order": "Coleoptera",
            "family": "undefined",
            "kingdomKey": 220884126,
            "phylumKey": 220884879,
            "classKey": 220885070,
            "orderKey": 220885243,
            "familyKey": 220885379,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "FAMILY",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884126": "Animalia",
                "220884879": "Arthropoda",
                "220885070": "Insecta",
                "220885243": "Coleoptera"
            },
            "synonym": false,
            "class": "Insecta"
        },
        {
            "key": 220884298,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884297,
            "parent": "undefined",
            "kingdom": "Fungi",
            "phylum": "Ascomycota",
            "order": "undefined",
            "kingdomKey": 220884287,
            "phylumKey": 220884296,
            "classKey": 220884297,
            "orderKey": 220884298,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "ORDER",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884287": "Fungi",
                "220884296": "Ascomycota",
                "220884297": "undefined"
            },
            "synonym": false,
            "class": "undefined"
        },
        {
            "key": 220884291,
            "datasetKey": "32ad19ed-6b89-447a-9242-795c0897f345",
            "parentKey": 220884290,
            "parent": "Rhizophydiales",
            "kingdom": "Fungi",
            "phylum": "Chytridiomycota",
            "order": "Rhizophydiales",
            "family": "undefined",
            "kingdomKey": 220884287,
            "phylumKey": 220884288,
            "classKey": 220884289,
            "orderKey": 220884290,
            "familyKey": 220884291,
            "scientificName": "undefined",
            "canonicalName": "undefined",
            "taxonomicStatus": "ACCEPTED",
            "rank": "FAMILY",
            "origin": "DENORMED_CLASSIFICATION",
            "numDescendants": 0,
            "numOccurrences": 0,
            "habitats": [],
            "nomenclaturalStatus": [],
            "threatStatuses": [],
            "descriptions": [],
            "vernacularNames": [],
            "higherClassificationMap": {
                "220884287": "Fungi",
                "220884288": "Chytridiomycota",
                "220884289": "Chytridiomycetes",
                "220884290": "Rhizophydiales"
            },
            "synonym": false,
            "class": "Chytridiomycetes"
        }
    ],
    "facets": []
}
````
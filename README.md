# LicitaNetwork
import pymongo
from scrapers.scraper_gobierno import scrape_gobierno
from scrapers.scraper_universidad import scrape_universidad

# Configuración de la base de datos MongoDB
client = pymongo.MongoClient("mongodb://mongo:27017/") # Usar el nombre del servicio de Docker
db = client["licitaciones_db"]
licitaciones_collection = db["licitaciones"]

def run_scrapers():
    print("Iniciando el proceso de scraping...")
    
    # Ejecutar scraper para sitio de gobierno
    gobierno_data = scrape_gobierno()
    if gobierno_data:
        licitaciones_collection.insert_many(gobierno_data)
        print(f"Se insertaron {len(gobierno_data)} licitaciones del gobierno.")
    
    # Ejecutar scraper para sitio de universidad
    universidad_data = scrape_universidad()
    if universidad_data:
        licitaciones_collection.insert_many(universidad_data)
        print(f"Se insertaron {len(universidad_data)} licitaciones de la universidad.")

    print("Proceso de scraping finalizado.")

if __name__ == "__main__":
    run_scrapers()

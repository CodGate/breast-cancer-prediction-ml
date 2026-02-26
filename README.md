from src.train_model import train
from src.evaluate_model import evaluate

def main():
    model = train()
    evaluate(model)

if __name__ == "__main__":
    main()
